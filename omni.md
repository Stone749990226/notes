![img](assets/vllm-omni-user-interface.png)



## OmniBase类

初始化时负责initialize stages

### generation

```python
# Main orchestrator loop polls each stage for completed requests
for stage_id, stage in enumerate(self.stage_list):
    result = stage.try_collect()  # Get completed request
    if result is None:
        continue

    # Store outputs from this stage
    engine_outputs = _load(result, obj_key="engine_outputs", shm_key="engine_outputs_shm")
    stage.set_engine_outputs(engine_outputs)

    # Check if there's a next stage to forward to
    next_stage_id = stage_id + 1
    if next_stage_id < len(self.stage_list):
        next_stage: OmniStage = self.stage_list[next_stage_id]

        # THIS IS WHERE STAGE TRANSITION HAPPENS
        next_inputs = next_stage.process_engine_inputs(
            self.stage_list,
            [request_id_to_prompt[req_id]]
        )

        # Submit to next stage
        task = {
            "type": OmniStageTaskType.GENERATE,
            "request_id": req_id,
            "engine_inputs": next_inputs[0],
            "sampling_params": sampling_params_list[next_stage_id],
        }
        next_stage.submit(task)
```

每个stage的try_collect方法是从stage的out_q中取数据，如果是大数据就从json中的engine_outputs_shm字段解析共享内存，否则直接读取engine_outputs

将这个阶段的结果使用`stage.set_engine_outputs(engine_outputs)`存储到`self.engine_outputs`字段中。

`orchestrator`会检查是否存在下一个阶段，如果存在，则调用 `process_engine_inputs()` 函数。

## _stage_worker

vLLM-Omni中核心工作进程函数，管理单个pipeline stage的完整生命周期。

使用python multiprocess库中的Queue数据结构进行通信，含有in_q和out_q两个参数，从in_q里get，向out_q里put

不同的stage之间并不是通过in_q和out_q直接相连，中间还经过一层Orchestrator（也就是OmniBase类），它会收集所有stage的输出，决定数据路由，管理pipeline流程

_stage_worker里初始化`OmniLLM`类，在此期间涉及到锁`fcntl.flock`确保安全性：如果多个进程同时操控一个GPU分配大量的显存，就可能会出现问题，因此需要加锁，代码里用到了`fcntl.LOCK_EX`排他锁和`fcntl.LOCK_NB`非阻塞模式。

```python
lock_file = f"/tmp/vllm_omni_device_{device_id}_init.lock"
# 1. 创建/打开锁文件
lock_fd = os.open(lock_file, os.O_CREAT | os.O_RDWR, 0o644)
try:
    # 2. 非阻塞尝试获取排他锁
    fcntl.flock(lock_fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
    # 3. 成功获取锁，写入进程PID
    os.ftruncate(lock_fd, 0)  # 清空文件
    os.write(lock_fd, f"{os.getpid()}\n".encode())
    os.fsync(lock_fd)  # 强制写入磁盘
    # 4. 执行需要同步的操作
    # ... 初始化GPU模型 ...
    
except BlockingIOError:
    # 锁被其他进程持有
    print(f"锁被占用，等待...")
    
finally:
    # 5. 释放锁
    fcntl.flock(lock_fd, fcntl.LOCK_UN)
    os.close(lock_fd)
```

`OmniLLM`是对vllm的`LLM`类进行的封装



