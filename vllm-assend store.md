# 类图结构

Connector分为两类

```python
class KVConnectorRole(enum.Enum):
    # 调度器负责协调和管理元数据
    SCHEDULER = 0

    # 负责实际加载和保存KV Cache
    WORKER = 1
```



`AscendStoreConnector`继承自`KVConnectorBase_V1 `抽象类，抽象类根据角色的不同分为两类方法

调度器角色需要实现：

```python
def get_num_new_matched_tokens(self, request, num_computed_tokens):
    # 1. 计算需要查询的 token 长度（可能丢弃不完整的 block）
    token_len = len(request.prompt_token_ids) // self._block_size * self._block_size
    
    # 2. 通过 RPC 查询 Worker 端，检查池中有多少 token 的 KVCache
    num_external_hit_tokens = self.client.lookup(token_len, request.block_hashes)
    
    # 3. 计算需要从池中加载的 token 数量
    need_to_allocate = num_external_hit_tokens - num_computed_tokens
    
    # 4. 记录加载规格
    self.load_specs[request.request_id] = LoadSpec(
        vllm_cached_tokens=num_computed_tokens,
        kvpool_cached_tokens=num_external_hit_tokens,
        can_load=False
    )
    
    return need_to_allocate, self.load_async
```

当一个全新的request进来，它的num_computed_tokens应该是0，然后计算需要查询的token长度，然后通过client，根据request的block_hashes成员(`list[BlockHash]`)查询目前的KVCache池子中是否有之前已经算过的前缀缓存。然后减去num_computed_tokens可以得到需要load的token数量。

num_computed_tokens也表示在HBM中已经找到的前缀缓存，看看在KV Cache pool中还有没有

```python
def update_state_after_alloc(self, request, blocks, num_external_tokens):
    # 1. 获取分配的 block IDs
    local_block_ids = []
    if num_external_tokens > 0:
        local_block_ids = blocks.get_block_ids()[0]
    
    # 2. 记录未完成的请求
    self._unfinished_requests[request.request_id] = (request, local_block_ids)
    self._unfinished_request_ids.add(request.request_id)
    
    # 3. 如果没有 load_spec，说明不需要从池中加载（正常来说在get_num_new_matched_tokens中，self.load_specs已经记录了这个request_id）
    if request.request_id not in self.load_specs:
        return
    
    # 4. 如果分配的 token 数为 0，标记为不能加载
    if num_external_tokens == 0:
        self.load_specs[request.request_id].can_load = False
        return
    
    # 5. 验证分配的 token 数是否匹配
    assert (
        num_external_tokens == 
        self.load_specs[request.request_id].kvpool_cached_tokens -
        self.load_specs[request.request_id].vllm_cached_tokens
    )
    
    # 6. 标记为可以加载
    self.load_specs[request.request_id].can_load = True

```

当调度器为request分配了block后，更新Connector的状态

需要记录的东西：request_id → (request对象, 分配的块IDs)，这样后续的加载操作知道应该把外部缓存加载到哪些块中。

```python
def build_connector_meta(self, scheduler_output):
    # 1. 判断是否跳过保存（consumer 角色不保存）
    force_skip_save = self.kv_role == "kv_consumer"
    
    # 2. 清理已完成的请求
    for finished_req_id in scheduler_output.finished_req_ids:
        self._request_trackers.pop(finished_req_id, None)
        self._unfinished_requests.pop(finished_req_id, None)
        self._unfinished_request_ids.discard(finished_req_id)
    
    # 3. 创建元数据对象
    meta = AscendConnectorMetadata(self._unfinished_request_ids)
    
    # 4. 处理新调度的请求（scheduled_new_reqs）
    for request in scheduler_output.scheduled_new_reqs:
        load_spec = self.load_specs.pop(request.req_id, None)
        
        # 计算本次要处理的 token 数量
        num_tokens_to_compute = (
            request.num_computed_tokens +
            scheduler_output.num_scheduled_tokens[request.req_id]
        )
        
        # 创建 RequestTracker 跟踪请求状态
        request_tracker = RequestTracker.from_new_request(
            request, num_tokens_to_compute
        )
        self._request_trackers[request.req_id] = request_tracker
        
        # 获取真实的 request 对象（包含 block_hashes）
        request_tuple = self._unfinished_requests.get(request.req_id)
        request_real = request_tuple[0]
        
        # 生成 ReqMeta（包含加载和保存信息）
        req_meta = ReqMeta.from_request_tracker(
            request_tracker,
            self._block_size,
            load_spec=load_spec,
            skip_save=force_skip_save,
            block_hashes=request_real.block_hashes,
            is_last_chunk=...,
            discard_partial_chunks=self._discard_partial_chunks,
        )
        
        if req_meta is not None:
            meta.add_request(req_meta)
    
    # 5. 处理缓存的请求（scheduled_cached_reqs）- decode 阶段
    if not force_skip_save:
        for i, req_id in enumerate(cached_reqs.req_ids):
            request_tracker = self._request_trackers[req_id]
            num_new_tokens = scheduler_output.num_scheduled_tokens[req_id]
            
            # 获取新生成的 token IDs
            request = self._unfinished_requests[req_id][0]
            num_current_tokens = request_tracker.token_len
            new_token_ids = request.all_token_ids[
                num_current_tokens:num_current_tokens + num_new_tokens
            ]
            
            # 更新 tracker
            new_block_ids = cached_reqs.new_block_ids[i]
            request_tracker.update(new_token_ids, new_block_ids)
            
            # decode 阶段不保存（只保存 prefill 的 KVCache）
            if request_tracker.token_len > len(request.prompt_token_ids):
                continue
            
            # 生成 ReqMeta
            req_meta = ReqMeta.from_request_tracker(...)
            if req_meta is not None:
                meta.add_request(req_meta)
    
    return meta
```

这个方法会根据scheduler_output重置Connector，发送ReqMeta信息

```python
def request_finished(self, request, block_ids):
    # 1. Consumer 角色不保存，直接释放
    if self.kv_role == "kv_consumer":
        return False, None
    
    # 2. 检查是否有保存的 token
    tracker = self._request_trackers.get(request.request_id)
    if tracker is not None and tracker.num_saved_tokens <= 0:
        return False, None  # 没有保存任何 token，直接释放
    
    # 3. 如果有 block_ids，说明需要延迟释放
    delay_free_blocks = len(block_ids) > 0
    
    if delay_free_blocks:
        logger.info("Delaying free of %d blocks for request %s",
                    len(block_ids), request.request_id)
    
    # 返回：(是否延迟释放, 可选的传输参数)
    return delay_free_blocks, None

```

**调用时机**：请求完成生成，即将释放 KVCache blocks 之前

**功能**：决定是否延迟释放 blocks（等待异步保存完成）

- 延迟释放是为了等待**异步保存**完成
- Worker 端通过 `get_finished()` 通知保存完成
- 避免在保存完成前覆盖 KVCache blocks