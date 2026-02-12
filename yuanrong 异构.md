

```c++
struct Blob {
    void *pointer = 0;
    uint64_t size = 0;
};

struct DeviceBlobList {
    // Constraint: The blobs under the same DeviceBlobList need to be under the same card.
    std::vector<Blob> blobs;
    int32_t deviceIdx = -1;
    int32_t srcOffset = 0;  // Sender's Data Starting Offset (Bytes)
};
```

设备内存可能是碎片化的，因此DeviceBlobList描述了**同一台显存设备**不同显存区域的地址信息

srcOffset：把blobs地址排成一行，从srcOffset开始到结束的部分是需要传输的部分

```c++
Status MGetH2D(const std::vector<std::string> &keys, const std::vector<DeviceBlobList> &devBlobList, std::vector<std::string> &failKeys, int32_t subTimeoutMs);
Status MSetD2H(const std::vector<std::string> &keys, const std::vector<DeviceBlobList> &devBlobList, const SetParam &setParam = {});
```

`MGetH2D`把keys分别对应的value分别写到devBlobList的每个blob里面

`MSetD2H`把DeviceBlobList对应的每个blob的数据读出来凑一起，写到key对应的value里面。注意一个key对应一个DeviceBlobList

Get和Set是对应key的value的

keys和devBlobList的vector长度需要一致

```c++
Status HeteroClient::MSetD2H(const std::vector<std::string> &keys, const std::vector<DeviceBlobList> &devBlobList, const SetParam &setParam)
{
    std::shared_future<AsyncResult> future = impl_->MSet(keys, devBlobList, setParam, AccessRecorderKey::DS_HETERO_CLIENT_MSETD2H);
    auto rc = future.get().status;
    return rc;
}
```

本质上调用了`ObjectClientImpl`的MGetH2D方法

```c++
std::shared_future<AsyncResult> ObjectClientImpl::MSet(const std::vector<std::string> &objectKeys,
                                                       const std::vector<DeviceBlobList> &devBlobList,
                                                       const SetParam &setParam, AccessRecorderKey accessRecorderKey)
{
    std::promise<AsyncResult> promise;
    AsyncResult result;
    std::shared_future<AsyncResult> future = promise.get_future().share();

    // Submit asynchronous task
    auto traceID = Trace::Instance().GetTraceID();
    future = asyncSetRPCPool_->Submit([this, traceID, objectKeys, devBlobList, setParam, accessPoint]() mutable {
        auto work = [this, objectKeys, devBlobList, setParam]() mutable {
            AsyncResult result;

            // Step1: execute Exist check
            std::vector<std::shared_ptr<Buffer>> bufferList;
            std::vector<bool> exists;
            auto rc = DeviceDataCreate(objectKeys, devBlobList, setParam, bufferList, exists);
            if (rc.IsError()) {
                result.status = rc;
                return result;
            }
            // Filter non-existing objects
            std::vector<std::string> nonExistobjectKeys;
            std::vector<DeviceBlobList> nonExistDevBlobList;
            std::vector<uint32_t> devices;
            for (size_t i = 0; i < objectKeys.size(); ++i) {
                if (!exists[i]) {
                    nonExistobjectKeys.emplace_back(objectKeys[i]);
                    nonExistDevBlobList.emplace_back(devBlobList[i]);
                    devices.emplace_back(devBlobList[i].deviceIdx);
                }
            }
            auto deviceCheckRc = CheckDeviceValid(devices);
            if (deviceCheckRc.IsError()) {
                result.status = deviceCheckRc;
                return result;
            }

            // If all objects already exist, return success immediately
            if (nonExistobjectKeys.empty()) {
                result.status = Status::OK();
                return result;
            }
            // Step3: Execute final MultiPublish operation
            {
                PerfPoint point(PerfKey::CLIENT_MULTI_PUBLISH_OBJECT);
                std::vector<std::vector<std::uint64_t>> blobSizes;
                blobSizes.reserve(nonExistDevBlobList.size());
                for (auto &devblob : nonExistDevBlobList) {
                    std::vector<uint64_t> sizeList;
                    sizeList.reserve(devblob.blobs.size());
                    for (auto &blob : devblob.blobs) {
                        sizeList.emplace_back(blob.size);
                    }
                    blobSizes.emplace_back(std::move(sizeList));
                }
                result.status = MultiPublish(bufferList, setParam, blobSizes);
                if (result.status.IsError()) {
                    return result;
                }
            }
            return result;
        };
        AsyncResult result = work();
        AccessRecord(accessPoint, result.status, devBlobList, objectKeys);
        return result;
    });
    return future;
}


```



```c++
Status ObjectClientImpl::DeviceDataCreate(const std::vector<std::string> &objectKeys, const std::vector<DeviceBlobList> &devBlobList, const SetParam &setParam,std::vector<std::shared_ptr<Buffer>> &bufferList, std::vector<bool> &exists)
{
    PrepareDataSizeList(dataSizeList, devBlobList, blobInfo)
    MultiCreate(objectKeys, dataSizeList, param, false, bufferList, exists);
    ComposeBufferData(bufferList, filterDevBlobList); // 把参数筛一下变成filterDevBlobList
    std::vector<Buffer *> bufferRawPtrList;
    bufferRawPtrList.reserve(bufferList.size());
    for (auto &buff : bufferList) {
        bufferRawPtrList.emplace_back(buff.get());
    }
    RETURN_IF_NOT_OK(devOcImpl_->MemCopyBetweenDevAndHost(filterDevBlobList, bufferRawPtrList,
                                                          aclrtMemcpyKind::ACL_MEMCPY_DEVICE_TO_HOST,
                                                          workerApi_[LOCAL_WORKER]->enableHugeTlb_));

    return Status::OK();
}
```



`DeviceDataCreate(objectKeys, devBlobList, setParam, bufferList, exists)`：在共享内存中为每一个key创建buffer对象，计算每一个DeviceBlobList的总数据大小，调用worker为其分配共享内存空间

在`DeviceDataCreate`的入参里bufferList是空的vector，`ObjectClientImpl::MultiCreate`会向bufferList依次填充刚刚初始化的Buffer结构体，含有`ObjectBufferInfo`并且会调用Buffer::CreateBuffer方法分配真正的内存地址空间。Buffer结构体本身并不占有一段内存空间，而是ObjectBufferInfo里的指针指向这块区域.

`MultiCreate` 中的 "Create" 指的是**创建共享内存 buffer（ShmUnit）**，而不是创建数据本身。它会检查key是否存在，当需要使用共享内存传输时创建共享内存buffer

`PrepareDataSizeList`会读取`devBlobList`，然后填写dataSizeList和blobInfo

例如，devBlobList为[[{ptr:0x010000, size: 1024}, {ptr:0x020000, size: 2048}]]，devBlobList的长度是1，有一个blobList是[{ptr:0x010000, size: 1024}, {ptr:0x020000, size: 2048}]，dataSizeList填入的长度不是1048+2048，而是还要加上一段填充，形成这样的结构：NumOfBuffers (n) | Off0 | Off1 | Offn | Padding | Buf1 | Buf2 | ... Bufn |（注意有n个缓冲区但是offset偏移量是从0-n有n+1个，offset0是第一个blob的起始位置，offset1是第二个blob的起始位置等，offsetn是第n个blob的起始位置也就是第n-1个的结束为止，offset[i]-offset[i-1]可以计算这个blob的大小），填充和真正的Buf1之间要和64对齐，所以填入的长度是8*（2+num）再对齐64，2涵盖NumOfBuffers (n) 和Off0这两位。总长度64+1024+2048=3136。

`void ComposeBufferData(std::vector<std::shared_ptr<Buffer>> &bufferList, const std::vector<DeviceBlobList> &devBlobList)`:每一个`Buffer`结构体指向的实际内存区域理论上应该是这样的结构：NumOfBuffers (n) | Off0 | Off1 | Offn | Padding | Buf1 | Buf2 | ... Bufn |，而`ComposeBufferData`只负责填充| NumOfBuffers (n) | Off0 | Off1 | Offn | 这一部分，后面真正的Buf还没有被填充，由MemCopyBetweenDevAndHost填充



`MemCopyBetweenDevAndHost`：使用ACL库将设备内存拷贝到主机共享内存

```c++
Status ClientDeviceObjectManager::MemCopyBetweenDevAndHost(const std::vector<DeviceBlobList> &devBlobList, std::vector<Buffer *> &bufferList, aclrtMemcpyKind copyKind, bool enableHugeTlb)
{
    DeviceBatchCopyHelper helper;
    helper.Prepare(devBlobList, bufferList, copyKind);
    auto deviceId = devBlobList[0].deviceIdx;
    aclResourceMgr_.SetD2HPolicyByHugeTlb(enableHugeTlb);
    INJECT_POINT("NO_USE_FFTS", [this]() {
        aclResourceMgr_.SetPolicyDirect();
        return Status::OK();
    });
    if (copyKind == aclrtMemcpyKind::ACL_MEMCPY_DEVICE_TO_HOST) {
        auto policy = aclResourceMgr_.GetD2HPolicy();
        if (policy == MemcopyPolicy::FFTS || policy == MemcopyPolicy::HUGE_FFTS) {
            return swapOutPool_->AclMemcpyBatchD2H(deviceId, helper.dstBuffers, helper.srcBuffers, helper.bufferMetas);
        } else {
            return swapOutPool_->AclMemcpyBatch(deviceId, helper.dstList, helper.dataSizeList, helper.srcList,
                                                helper.dataSizeList, copyKind, helper.batchSize);
        }
    }
    auto policy = aclResourceMgr_.GetH2DPolicy();
    if (policy == MemcopyPolicy::FFTS || policy == MemcopyPolicy::HUGE_FFTS) {
        PrintGetPerfInfo(helper);
        return swapInPool_->AclMemcpyBatchH2D(deviceId, helper.srcBuffers, helper.dstBuffers, helper.bufferMetas);
    } else {
        return swapInPool_->AclMemcpyBatch(deviceId, helper.dstList, helper.dataSizeList, helper.srcList,
                                           helper.dataSizeList, copyKind, helper.batchSize);
    }
}
```

Prepare会将bufferList中的[blob_count(8字节)] [offset_0] [offset_1] ... [offset_n] [data_1] ... [data_n]全部解析出来，存到helper里的`srcList`或`dstList`（根据拷贝方向）

默认使用的是`MemcopyPolicy::FFTS`



# MGetH2D调用路径分析



## workerApi

```c++
std::vector<std::shared_ptr<IClientWorkerApi>> workerApi_;
enum WorkerNode : uint32_t { 
    LOCAL_WORKER = 0,      // 本地Worker（主节点）
    STANDBY1_WORKER,       // 备用Worker 1
    STANDBY2_WORKER        // 备用Worker 2
};

```

采用策略模式的设计，IClientWorkerApi是一个接口，客户端通过接口与Worker交互

ObjectClientImpl 作为代理，将客户端请求转发给当前可用的 Worker，对上层应用屏蔽了 Worker 切换的复杂性

```c++
Status ObjectClientImpl::GetAvailableWorkerApi(std::shared_ptr<IClientWorkerApi> &workerApi,
                                               std::unique_ptr<Raii> &raii)
{
    WorkerNode id = currentNode_;
    workerApi = workerApi_[id];
    if (workerApi == nullptr) {
        workerApi = workerApi_[LOCAL_WORKER];
        RETURN_IF_NOT_OK(CheckConnection());
    } else {
        RETURN_IF_NOT_OK(CheckConnection(id));
    }
    workerApi->IncreaseInvokeCount();
    raii = std::make_unique<Raii>([workerApi]() { workerApi->DecreaseInvokeCount(); });
    return Status::OK();
}
```

当发生故障是，会调用SwitchWorkerNode() 切换到下一个备用节点，更新 currentNode_ 原子变量，后续所有请求自动路由到新的 Worker，如果主 Worker 恢复，可以通过 TrySwitchBackToLocalWorker() 切回

其继承的基类`ClientWorkerCommonApiAttribute`有一个私有成员`std::atomic<uint64_t> invokeCount_{ 0 };`，追踪目前有多少个Rpc使用这个workerApi进行连接，可以判断workerApi是否空闲，空闲才能安全地切换或者关闭链接，避免在操作中断开连接导致数据不一致。用Raii确保workerApi在析构时自动减少计数器。

### ClientWorkerRemoteApi RPC原理

#### Step1:初始化建立连接

```c++
Status ClientWorkerRemoteApi::Init(int32_t requestTimeoutMs, int32_t connectTimeoutMs)
{
    // 1. 创建 RPC 通道 (底层网络连接)
    std::shared_ptr<RpcChannel> channel;
    channel = std::make_shared<RpcChannel>(hostPort_, cred_);
    
    // 2. 如果启用共享内存，配置 Unix Domain Socket
    if (shmEnabled_) {
        channel->SetServiceUdsEnabled(WorkerOCService_Stub::FullServiceName(),
                                      GetServiceSockName(ServiceSocketNames::DEFAULT_SOCK));
    }
    
    // 3. 创建 RPC Stub (客户端代理)
    stub_ = std::make_unique<WorkerOCService_Stub>(channel, connectTimeoutMs);
    
    return Status::OK();
}

```

#### Step2：准备请求

```c++
Status ClientWorkerRemoteApi::Get(const GetParam &getParam, uint32_t &version, 
                                  GetRspPb &rsp, std::vector<RpcMessage> &payloads)
{
    const int64_t &subTimeoutMs = getParam.subTimeoutMs;
    GetReqPb req;  // Protocol Buffer 请求对象
    int64_t rpcTimeout;
    
    // PreGet准备请求参数，填充req
    RETURN_IF_NOT_OK(PreGet(getParam, subTimeoutMs, req, rpcTimeout));
    
    Status status = RetryOnError(
        std::max<int32_t>(requestTimeoutMs_, subTimeoutMs),
        [this, &req, &rsp, &payloads, &getStatus](int32_t realRpcTimeout) {
            RpcOptions opts;
            opts.SetTimeout(realRpcTimeout);

            // 生成签名（AK/SK 认证）
            RETURN_IF_NOT_OK(signature_->GenerateSignature(req));

            // 核心：通过 stub 发起 RPC 调用
            getStatus = stub_->Get(opts, req, rsp, payloads);

            // 检查响应状态，决定是否重试
            RETURN_IF_NOT_OK(getStatus);
            Status recvStatus = Status(static_cast<StatusCode>(rsp.last_rc().error_code()), 
                                       rsp.last_rc().error_msg());
            if (IsRpcTimeoutOrTryAgain(recvStatus) || ...) {
                return recvStatus;  // 触发重试
            }
            return Status::OK();
        },
        []() { return Status::OK(); }, RETRY_ERROR_CODE, rpcTimeout);


```

`stub_->Get()` 是关键，它会：

- 将 `GetReqPb` 序列化为 Protocol Buffers 二进制格式
- 通过 `RpcChannel` 发送到 worker 节点
- 等待响应并反序列化到 `rsp`

#### Step4：网络传输层

- 传输

  : 根据配置选择传输方式：

  - **TCP/ZMQ**: 跨节点通信（默认）
  - **Unix Domain Socket**: 本地通信（零拷贝优化）
  - **RDMA**: 高性能网络（可选，需要硬件支持）

- **Payload 处理**: 对于大数据，使用 `payloads` 参数传输实际数据（避免在 protobuf 中嵌入大块数据）

```protobuf
service WorkerOCService {
  rpc Get (GetReqPb) returns (GetRspPb) {
    option (datasystem.unary_socket_option) = true;      // 使用 unary 模式
    option (datasystem.recv_payload_option) = true;      // 支持接收 payload
  }
}
```



#### Step5：**服务端接收 - WorkerOCServiceImpl**

```c++
Status WorkerOCServiceImpl::Get(
    std::shared_ptr<ServerUnaryWriterReader<GetRspPb, GetReqPb>> serverApi)
{
    ReadLock noRecon;
    // 1. 验证 worker 状态（是否正在重启、是否健康等）
    RETURN_IF_NOT_OK(ValidateWorkerState(noRecon, reqTimeoutDuration.CalcRemainingTime()));
    
    // 2. 委托给具体的 Get 处理器
    return getProc_->Get(serverApi);
}

```

请求接受与初始化：

```c++
Status WorkerOcServiceGetImpl::Get(
    std::shared_ptr<ServerUnaryWriterReader<GetRspPb, GetReqPb>> &serverApi)
{
    // 1. 创建 GetRequest 对象（封装整个请求的状态）
    auto request = std::make_shared<GetRequest>(AccessRecorderKey::DS_POSIX_GET);
    
    // 2. 从 RPC 通道读取 Protocol Buffer 请求
    GetReqPb req;
    RETURN_IF_NOT_OK(serverApi->Read(req));
    
    // 3. 提取客户端 ID（用于引用计数和权限管理）
    auto clientId = ClientKey::Intern(req.client_id());
    LOG(INFO) << "Get start from client:" << clientId;
    
    // 4. 认证：验证 Token/AK/SK
    std::string tenantId;
    RETURN_IF_NOT_OK(worker::Authenticate(akSkManager_, req, tenantId));
    
    // 5. 提取超时参数
    int64_t subTimeout = req.sub_timeout();  // 订阅超时（用于异步等待）
    int64_t timeout = reqTimeoutDuration.CalcRealRemainingTime();  // 总超时
    
    // 6. 初始化 GetRequest（解析对象列表、设置响应通道等）
    RETURN_IF_NOT_OK(request->Init(tenantId, req, memoryRefTable_, 
                                   serverApi, threadPool_, clientId));

```

```protobuf
message GetReqPb {
  repeated string object_keys = 2;      // 要获取的对象列表
  int64 sub_timeout = 1;                // 订阅超时
  string client_id = 3;                 // 客户端 ID
  repeated uint64 read_offset_list = 6; // 部分读取的偏移量
  repeated uint64 read_size_list = 7;   // 部分读取的大小
  bool no_query_l2cache = 8;            // 是否跳过 L2 缓存
  // ... 认证字段
}

```

`repeated string object_keys = 2;`这个数据结构就会存放key，object_prosix.proto会编译成这样

```c++
  // repeated string object_keys = 2;
  int object_keys_size() const;
  const std::string& object_keys(int index) const;
  void set_object_keys(int index, const std::string& value);
  std::string* add_object_keys();
  void add_object_keys(const std::string& value);
  void clear_object_keys();
  ::google::protobuf::RepeatedPtrField<std::string>* mutable_object_keys();

```

决定是否要进行异步处理：

```c++
Status WorkerOcServiceGetImpl::Get(//接着
	if (serverApi->EnableMsgQ()) {
        // 如果启用消息队列，将处理逻辑提交到线程池异步执行
        std::string traceID = Trace::Instance().GetTraceID();
        threadPool_->Execute([=]() mutable {
            TraceGuard traceGuard = Trace::Instance().SetTraceNewID(traceID);

            // 检查是否已超时
            auto elapsed = static_cast<int64_t>(timer.ElapsedMilliSecond());
            if (elapsed >= timeout) {
                LOG(ERROR) << "RPC timeout. time elapsed " << elapsed;
                serverApi->SendStatus(Status(K_RUNTIME_ERROR, "Rpc timeout"));
            } else {
                // 调整剩余超时时间
                reqTimeoutDuration.Init(timeout - elapsed);
                auto newSubTimeout = std::max<int64_t>(subTimeout - elapsed, 0);

                // 核心处理逻辑
                ProcessGetObjectRequest(newSubTimeout, request);
            }
        });
    } else {
        // 同步处理（直接在当前线程执行）
        ProcessGetObjectRequest(subTimeout, request);
    }

```

服务器对于rpc调用的核心执行函数：**ProcessGetObjectRequest** ，也就是Get操作的核心逻辑，其中ReturnToClient返回rpc结果响应

```c++
Status WorkerOcServiceGetImpl::ProcessGetObjectRequest(
    int64_t subTimeout, std::shared_ptr<GetRequest> &request)
{    
    // ========== 步骤 1: 尝试从本地获取 ==========
    std::set<ReadKey> remoteObjectKeys;  // 存储本地未找到的对象
    RETURN_IF_NOT_OK(TryGetObjectFromLocal(request, remoteObjectKeys));
    // TryGetObjectFromLocal的处理逻辑：逐个处理对象 → 本地能取就取 → 本地不能取的进 remote 集合 → 大量对象时并行化 → 处理错误 → 提交淘汰 → 返回更新后的请求状态
    
    // 如果所有对象都在本地找到，直接返回
    RETURN_OK_IF_TRUE(request->AlreadyReturn());
    
    // ========== 步骤 2: 注册订阅（如果需要异步等待）==========
    // Get时现在拿不到并不代表对象不存在，只是可能还没就绪，远端拉取需要时间
    if (subTimeout > 0) {
        request->Register(&workerRequestManager_);
    }
    
    // ========== 步骤 3: 从远程获取未命中的对象 ==========
    RETURN_IF_NOT_OK(TryGetObjectFromRemote(subTimeout, request, 
                                            std::move(remoteObjectKeys)));
    RETURN_OK_IF_TRUE(request->AlreadyReturn());
    
    // ========== 步骤 4: 决定立即返回还是异步等待 ==========
    int64_t remainingTimeMs = reqTimeoutDuration.CalcRealRemainingTime();
    
    if (request->GetNotReadyCount() == 0 ||  // 所有对象都准备好
        subTimeout == 0 ||                    // 不支持订阅
        remainingTimeMs <= 0) {               // 超时
        
        // 立即返回响应
        return request->ReturnToClient();
    }
    
    // ========== 步骤 5: 设置异步定时器 ==========
    auto timer = std::make_unique<TimerQueue::TimerImpl>();
    request->GetServerApi()->SetRequestInProgress();
    
    RETURN_IF_NOT_OK(TimerQueue::GetInstance()->AddTimer(
        std::min<int64_t>(subTimeout, remainingTimeMs),
        [weakThis, request, ...]() {
            // 超时回调：返回部分结果
            LOG(ERROR) << "Get request times out, satisfied num: " 
                       << request->GetReadyCount()
                       << ", waiting num: " << request->GetNotReadyCount();
            request->ReturnToClient();
        },
        *timer));
    
    request->SetTimer(std::move(timer));
    return Status::OK();
}

```

> 怎么知道从远端哪一个worker去拿对象呢？
>
> 数据面在worker：对象实际存放在worker的本地内存/L2中，L2Cache是远程存储服务（OBS华为云等），所有worker共享L2Cache。每个worker可以配置本地SSD作为spill目录，当DRAM不足时，数据可以溢出到本地SSD
> 控制面在master：维护对象元数据+位置列表
>
> 默认采用分布式Master模式`enable_distributed_master = true`，每个Worker都内嵌一个Master，使用 consistent hashing 分片元数据
>
> `src/datasystem/master/object_cache/oc_metadata_manager.h`里定义了`ObjectMeta`结构体
> meta：对象元信息，如大小，版本，写模式，数据格式
> locations: unordered_map<ImmutableString, AckState>，其key是worker地址，value是ack状态
>
> `OCMetadataManager`里有几个重要成员：
>
> 1. Master侧元数据表：metaTable_：tbb::concurrent_hash_map<ImmutableString, ObjectMeta>，这个是objectkey->ObjectMeta的映射表
> 2. Master侧订阅结构（长轮询/等待）request2SubMeta_和objkey2ReqId：用于没有找到时订阅，等待对象发布
>
> metaTable_并不是一个全局的映射表，而是分片的，数据系统有多个Master节点，每个worker内嵌一个Master，当查找一个key例如"object_b"的时候，先调用`uint32_t hash = hashFunction_(key);`计算哈希值，默认的哈希函数是`MurmurHash3_32`，然后HashRing这个类有个数据结构`std::map<HashPosition, WorkerAddr> tokenMap_;`，可以根据hash值知道去哪一个WorkerAddr里找`auto iter = tokenMap_.upper_bound(keyHash);`
>
> 这样设计的好处是：如果所有元数据都存储在一个Master，当集群有数百万个对象时，单个Master会成为瓶颈，并且存在单点故障
>
> 需要注意分清楚元数据与路由信息，路由信息不会成为瓶颈。
>
> 每个Worker都有一个HashRing实例，也就都有自己的tokenMap_，本地只读访问，无需访问请求，存储的数据量极小（就是HashPosition到WorkerAddr的映射）。tokenMap只会在以下情况下更新：worker加入/离开集群、worker故障。所有workers通过ETCD的Watch机制监听hashring的变化，同步更新自己的tokenMap

#### Step6：响应返回

WorkerOcServiceGetImpl::Get()
  ↓ (填充 GetRspPb)
WorkerOCServiceImpl::Get()
  ↓ (返回 Status)
RPC 框架序列化响应
  ↓ (Protocol Buffers 序列化)
网络传输 (TCP/ZMQ/UDS)
  ↓
客户端 stub_->Get() 返回
  ↓ (反序列化 GetRspPb)
ClientWorkerRemoteApi::Get() 返回
  ↓
用户代码获得结果

> ### 优化技术1：零拷贝优化
>
> 核心思想：当Client和Worker都在同一台机器上时，使用**共享内存+Unix Domain Socket传递文件描述符**的形式实现零拷贝

## NPU FFTS(**Fast Task Submission**)

```c++
用户代码
  ↓
AsyncAclMemCopyPool::MemcpyBatchH2D()
  ↓ 创建 FftsPipelineH2DCopier 对象
  ↓
FftsPipelineH2DCopier::ExecuteMemcpy()
  ├─→ AllocAndInitTransferBuffers()  // 分配中间缓冲区
  │     ├─→ AclHostMemMgr::Allocate()   // 分配 Host Pinned Memory
  │     └─→ AclDeviceMemMgr::Allocate() // 分配 Device 中间缓冲区
  │
  ├─→ [h2hCopyPool_] 并行执行 H2H 拷贝（多线程）
  │     └─→ AclHostMemMgr::HostMemoryCopy()  // 用户内存 → Pinned Memory
  │
  └─→ [fftsCopyPool_] 执行 FFTS 任务（单线程）
        ├─→ InitAclResource()
        │     ├─→ FftsDispatcher::Init()
        │     ├─→ FftsDispatcher::CreateFftsCtxs(1)
        │     ├─→ AclResourceManager::CreateAclRtStream() × 2
        │     └─→ AclResourceManager::CreateRtNotify() × 4
        │
        ├─→ NotifyStart()  // 初始化 Notify 信号
        │
        └─→ SubmitToStream() [循环处理每个对象]
              ├─→ RtNotifyWait(toDestDone[i%2], secondaryStream)
              │
              ├─→ aclrtMemcpyAsync()  // H2D 标准拷贝到中间缓冲区
              │     (Pinned Memory → Device 中间缓冲区)
              │
              ├─→ RtNotifyRecord(toPinDone[i%2], secondaryStream)
              │
              ├─→ RtNotifyWait(toPinDone[i%2], primaryStream)
              │
              ├─→ [循环处理每个 Blob]
              │     ├─→ FftsDispatcher::MemcpyAsync() //这里只是填充一个Context结构体
              │     │     └─→ InitFftsDescSdma()  // 构建 SDMA 上下文
              │     │
              │     └─→ FftsDispatcher::AddTaskDependency()  // 添加依赖
              │
              ├─→ FftsDispatcher::LaunchFftsTask() // 把之前攒的SDMA描述符一次性下发给硬件调度器执行
              │     ├─→ ConstructFftsSqe()  // 构建 SQE
              │     ├─→ ConstructFftsTask() // 构建任务信息
              │     └─→ RtFftsPlusTaskLaunchWithFlag()
              │           └─→ AclDeviceManager::RtGeneralCtrl()
              │                 └─→ [ACL Runtime API]
              │                       └─→ [NPU SDMA 硬件执行]
              │
              ├─→ FftsDispatcher::ReuseCtx(0)  // 重置上下文
              │
              └─→ RtNotifyRecord(toDestDone[i%2], primaryStream)

```



## RemoteH2D实现原理

### 准备工作

```c++
Status MemMmap::Initialize(uint64_t size, bool populate, bool hugepage){
    Status rc = SetupFileMapping(size, flags, true);
    if (rc.IsOk()) {
        // If urma or rdma is enabled, register the memory.
        RETURN_IF_NOT_OK(RegisterFastTransportMemory(pointer_, mmapSize_));
        // If Remote H2D is enabled, pin and register the npu memory
        RETURN_IF_NOT_OK(RegisterHostMemory(pointer_, mmapSize_));
    }
}

Status RegisterHostMemory(void *segAddress, const uint64_t &segSize)
{
    (void)segAddress;
    (void)segSize;
#ifdef BUILD_HETERO
    if (IsRemoteH2DEnabled() && FLAGS_urma_register_whole_arena && segAddress != nullptr) {
        RETURN_IF_NOT_OK(RemoteH2DManager::Instance().RegisterHostMemory(segAddress, segSize));
    }
#endif
    return Status::OK();
}
```

最终调用`RemoteH2DManager::RegisterHostMemory`

```c++
// Pin the mmaped memory so it can be registered to NPU device.
mlock(data, dataSize);  // 锁定物理页

// Register Host Memory on all allowed devices
for (const int32_t &devId : workerDeviceIds_) {
    // 调用 ACL API 注册主机内存到 NPU
    acl::AclDeviceManager::Instance()->DSP2PRegisterHostMem(
        data, dataSize, &segmentInfo, permissions
    );
    
    // 保存 segment info
    hostSegmentMap_[devId][castedData] = hostSegment;
}
```





### 传输实现

当启用RH2D时，将Buffer分为两类：本地数据源和远程数据源

```c++
for (size_t i = 0; i < devBlobList.size(); i++) {
    auto &buffer = existBufferList[i];
    if (buffer == nullptr) continue;
    
    if (buffer->GetRemoteHostInfo() == nullptr) {
        // 本地数据源
        localSourceDevBlobList.emplace_back(devBlobList[i]);
        localSourceBufferList.emplace_back(buffer);
    } else {
        // 远程数据源，按 rootInfo 分组
        std::string rootInternal = buffer->GetRemoteHostInfo()->rootInfo.internal();
        // 使用 rootInfoToIndexMapping 将相同远程源的数据分到同一组
        remoteSourceDevBlobList[index].emplace_back(&devBlobList[i]);
        remoteSourceBufferList[index].emplace_back(buffer);
    }
}
```

对于本地数据源，使用H2D内存拷贝，对于远程数据源，走`ImportSegAndReadHostMemory`函数

#### 第一步：初始化P2P通信连接

```c++
// 获取远程 worker 的 rootInfo（所有 buffer 来自同一远程源，所以取第一个）
auto &rootInfo = existBufferList[0]->GetRemoteHostInfo()->rootInfo;

// 初始化 P2P 通信器（RECEIVER 角色）
P2pKind kind = P2P_RECEIVER;
std::shared_ptr<RemoteH2DContext> p2pComm; // 出参，会被P2PCommInitRootInfo函数赋值
RemoteH2DManager::Instance().P2PCommInitRootInfo(
    rootInfo.internal(), 
    rootInfo, 
    kind, 
    p2pComm
);

```

这一步建立了 client NPU 与远程 worker NPU 之间的 P2P 通信通道（基于 HCCL）

#### 第二步：导入Remote HOST内存段并且构造传输条目

```c++
std::vector<P2pScatterEntry> entries(existBufferList.size());

for (size_t i = 0; i < existBufferList.size(); i++) {
    auto buffer = existBufferList[i];
    auto remoteHostInfo = buffer->GetRemoteHostInfo();
    auto &seg = remoteHostInfo->segmentInfo;      // 远程内存段信息
    auto &hostDataInfo = remoteHostInfo->dataInfo; // 数据在段中的位置
    auto &blobs = devBlobList[i]->blobs;          // 目标设备内存
    
    // 导入远程主机内存段（注册到本地 NPU）
    RemoteH2DManager::Instance().ImportHostSegment(seg);
    
    // 构造 P2pScatterEntry
    auto &entry = entries[i];
    // 源地址：远程主机内存的虚拟地址
    entry.ddrBuf = reinterpret_cast<void *>(
        seg.seg_va() + seg.seg_data_offset() + hostDataInfo.offset()
    );
    entry.numEl = hostDataInfo.sizes_size();  // blob 数量
    
    // 目标地址：本地 NPU 设备内存
    for (size_t j = 0; j < entry.numEl; j++) {
        dstBufs[i][j] = blobs[j].pointer;  // 设备内存指针
        counts[i][j] = blobs[j].size;      // 数据大小
    }
    
    entry.dstBufs = dstBufs[i].data();
    entry.counts = counts[i].data();
    entry.dataType = HCCL_DATA_TYPE_UINT8;
}
```

#### 第三步：批量Scatter传输

```c++
RemoteH2DManager::Instance().ScatterBatch(
    entries.data(), 
    entries.size(), 
    p2pComm
);
```

执行实际的数据传输，从远程主机内存Scatter到本地NPU设备内存

> #### RemoteH2DHostInfo 的来源
>
> 在 client 执行 batch get 时，由 worker 端填充的。
>
> ```c++
> Status WorkerOcServiceGetImpl::HandleBatchSubResponse(){
>     if (IsRemoteH2DEnabled() && (subResp.data_source() == DataTransferSource::DATA_DELAY_TRANSFER)
>     && subResp.has_remote_host_segment() && subResp.has_root_info()) {
>     auto hostInfo = std::make_shared<RemoteH2DHostInfo>();
>     hostInfo->segmentInfo = std::move(subResp.remote_host_segment());
>     hostInfo->rootInfo = std::move(subResp.root_info());
>     hostInfo->dataInfo = std::move(subResp.data_info());
>     objectKV.GetObjEntry()->SetRemoteHostInfo(*objectKV.commId_, hostInfo);
> }
> }
> ```
>
> 

## GPU新接口设计



MGetH2D核心函数：

```c++
Status ObjectClientImpl::HostDataCopy2Device(std::vector<DeviceBlobList> &devBlobList,
                                             std::vector<Buffer *> &existBufferList)
{
    if (!IsRemoteH2DEnabled()) {
        RETURN_IF_NOT_OK(devOcImpl_->MemCopyBetweenDevAndHost());
    } else {
        // 走RH2D
        // GPU的RH2D需要用到GPU Direct RDMA技术，这个还没有学习，打算先实现简单的本机拷贝，有了初始版本再实现下面这个分支。
    }
}
```

MSetD2H核心函数：

```c++
Status ObjectClientImpl::DeviceDataCreate(const std::vector<std::string> &objectKeys, const std::vector<DeviceBlobList> &devBlobList, const SetParam &setParam, std::vector<std::shared_ptr<Buffer>> &bufferList, std::vector<bool> &exists)
{
    RETURN_IF_NOT_OK(PrepareDataSizeList(dataSizeList, devBlobList, blobInfo));
    RETURN_IF_NOT_OK(MultiCreate(objectKeys, dataSizeList, param, false, bufferList, exists));
    ComposeBufferData(bufferList, filterDevBlobList);
    RETURN_IF_NOT_OK(devOcImpl_->MemCopyBetweenDevAndHost();
    return Status::OK();
}
```

最后一行也调用了`MemCopyBetweenDevAndHost`函数

基于以上分析可以看出，上层封装已经很好，关键在于实现`MemCopyBetweenDevAndHost`的GPU版本

```c++
// ClientDeviceObjectManager有两个成员
std::unique_ptr<AsyncAclMemCopyPool> swapOutPool_;
std::unique_ptr<AsyncAclMemCopyPool> swapInPool_;
// MemCopyBetweenDevAndHost核心部分：
if (copyKind == MemcpyKind::DEVICE_TO_HOST) {
    auto policy = aclResourceMgr_.GetD2HPolicy();
    if (policy == MemcopyPolicy::FFTS || policy == MemcopyPolicy::HUGE_FFTS) {
        return swapOutPool_->AclMemcpyBatchD2H();
    } else {
        return swapOutPool_->AclMemcpyBatch();
    }
}
auto policy = aclResourceMgr_.GetH2DPolicy();
if (policy == MemcopyPolicy::FFTS || policy == MemcopyPolicy::HUGE_FFTS) {
    PrintGetPerfInfo(helper);
    return swapInPool_->AclMemcpyBatchH2D();
} else {
    return swapInPool_->AclMemcpyBatch();
}
```

### IAsyncMemCopyPool（新增）

因此新增接口类`IAsyncMemCopyPool`，为设备无关的异步内存拷贝提供统一抽象接口

**位置**：`src/datasystem/client/object_cache/device/async_mem_copy_pool.h`

接口：

`MemcpyBatchH2D()`：批量 Host → Device 拷贝

`MemcpyBatchD2H()`：批量 Device → Host 拷贝

`MemcpyBatch()`：单次异步拷贝

GPU目前先支持MemcpyBatch方法，NPU实现所有的方法（另外两种方法需要用到NPU的FFTS技术先忽略）

### AsyncCudaMemCopyPool（新增）

GPU 异步拷贝池实现

**位置**：`src/datasystem/client/object_cache/device/nvidia/async_cuda_mem_copy_pool.{h,cpp}`

实现方式：传统的GPU拷贝实现是`cudaMemcpyAsync`，使用GPU Direct storage技术的拷贝实现是`cuFileWrite`和`cuFileRead`。但是GPU Direct Storage技术处理的是硬盘SSD与显存的直接通信，首先打开一个磁盘上的文件获得文件描述符fd，cuda将操作系统文件描述符fd转换为`CUfileHandle_t`

```c++
typedef struct CUfileDescr_t {
	enum CUfileFileHandleType type; /* type of file being registered */
	union {
		int fd; 		/* Linux   */
		void *handle; 		/* Windows */
	} handle;
        const CUfileFSOps_t *fs_ops;     /* file system operation table */
}CUfileDescr_t;

ssize_t cuFileWrite(CUfileHandle_t fh, const void *bufPtr_base, size_t size, off_t file_offset, off_t bufPtr_offset);
```

但是由于我们的数据是存在共享内存里的，并不是存在磁盘上，也获取不了文件描述符，无法使用GPU Direct Storage技术。只能使用传统的`cudaMemcpyAsync`，该函数实际上也是调用内存与显存的DMA而不是CPU逐字节拷贝。

核心成员：

- `vector<cudaStream_t>`：CUDA stream 池

### ClientDeviceObjectManager（修改）

该类是ObjectClientImpl的成员`std::unique_ptr<ClientDeviceObjectManager> devOcImpl_{ nullptr };`

需要修改ClientDeviceObjectManager的成员，由

```c++
std::unique_ptr<AsyncAclMemCopyPool> swapOutPool_;
std::unique_ptr<AsyncAclMemCopyPool> swapInPool_;
```

修改为

```c++
shared_ptr<IAsyncMemCopyPool> swapOutPool_;
shared_ptr<IAsyncMemCopyPool> swapInPool_;
```

通过接口统一支持 NPU 与 GPU copy pool

### CudaDeviceManager

实现相关的方法

```c++
Status CudaDeviceManager::SetDevice(int32_t deviceId)
Status CudaDeviceManager::CreateStream(void **stream)
Status CudaDeviceManager::MemcpyAsync(void *dst, size_t dstMaxSize, const void *src, size_t count, MemcpyKind kind, void *stream)
Status CudaDeviceManager::SynchronizeStream(void *stream)
```

| DeviceManager函数 | ACL对应                                                      | Cuda对应                                                     | 区别              |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------- |
| SetDevice         | `aclError aclrtSetDevice(int32_t deviceId)`                  | `cudaError_t cudaSetDevice (int device);`                    | 无                |
| CreateStream      | `aclError aclrtCreateStream(aclrtStream *stream)`            | `cudaError_t cudaStreamCreate	(cudaStream_t *pStream) 	` | 无                |
| MemcpyAsync       | `aclError aclrtMemcpyBatch(void **dsts, size_t *destMaxs, void **srcs, size_t *sizes, size_t numBatches, aclrtMemcpyBatchAttr *attrs, size_t *attrsIndexes, size_t numAttrs, size_t *failIndex)` | `cudaError_t cudaMemcpyAsync	(void * dst,const void * src,size_t count,enum cudaMemcpyKind kind, cudaStream_t stream = 0)` | cuda无destMax参数 |
| SynchronizeStream | `aclError aclrtSynchronizeStream(aclrtStream stream)`        | `cudaError_t cudaStreamSynchronize (cudaStream_t stream) 	` | 无                |
| MemcpyBatchAsync  |                                                              | `__host__cudaError_t cudaMemcpyBatchAsync ( const void** dsts, const void** srcs, const size_t* sizes, size_t count, cudaMemcpyAttributes* attrs, size_t* attrsIdxs, size_t numAttrs, cudaStream_t stream )`[CUDA Runtime API :: CUDA Toolkit Documentation](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html#group__CUDART__MEMORY_1g6126baf5d881835091c59e48890d6854) |                   |

## 测试

`tests/st/device/hetero_d2h_test.cpp`已经提供了测试，可以复用到GPU设备上

### 单机测试框架的详细实现

#### 继承关系

```
HeteroD2HThroughTcpTest 
  ↓ 继承
DevTestHelper 
  ↓ 继承
OCClientCommon 
  ↓ 继承
ExternalClusterTest 
  ↓ 继承
ClusterTest
```

#### 配置阶段

在 `HeteroD2HThroughTcpTest::SetClusterSetupOptions()` 中配置集群参数：

- `opts.numWorkers = 2` - 启动2个Worker
- `opts.numEtcd = 1` - 启动1个ETCD
- `opts.enableDistributedMaster = "false"` - 禁用分布式Master
- `opts.workerGflagParams` - Worker启动参数（共享内存大小、日志级别等）

```c++
class HeteroD2HThroughTcpTest : public DevTestHelper {
    void SetClusterSetupOptions(ExternalClusterOptions &opts) override
    {
        auto workerNum = 2;
        opts.numWorkers = workerNum;
        opts.workerGflagParams =
            " -ipc_through_shared_memory=false -log_monitor=true -v=1 -authorization_enable=true "
            "-shared_memory_size_mb=4096 "
            "-enable_fallocate=false -arena_per_tenant=2 ";
        opts.enableDistributedMaster = "false";
        opts.numEtcd = 1;
        FLAGS_v = 1;
    }
}
```

#### SetUp阶段

`ClusterTest::SetUp()` 执行：

```c++
void ClusterTest::SetUp() {
    CommonTest::SetUp();           // 1. 创建测试目录
    DS_ASSERT_OK(Init());          // 2. 初始化集群配置
    ASSERT_TRUE(cluster_ != nullptr);
    killTimerPtr_ = ...;           // 3. 创建超时定时器（默认80秒）
    DS_ASSERT_OK(cluster_->Start()); // 4. 启动集群
}
```

#### 4. **Init 阶段** ([common.cpp:124-132](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/tests/st/cluster/common.cpp#L124-L132))

`ExternalClusterTest::Init()` 执行：

```cpp
Status ExternalClusterTest::Init() {
    ExternalClusterOptions opts;
    SetClusterSetupOptions(opts);  // 调用测试类的配置方法
    SetDefaultOptions(opts);       // 分配端口、设置目录等
    cluster_ = std::make_unique<ExternalCluster>(opts);
    return Status::OK();
}
```

在 `SetDefaultOptions()` 中：

- 为每个Worker分配空闲端口
- 为ETCD分配客户端端口和服务端口
- 设置根目录为测试用例专属目录
- 设置Unix domain socket目录

#### 5. **Start 阶段** ([base_cluster.h:238-248](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/tests/st/cluster/base_cluster.h#L238-L248))

`BaseCluster::Start()` 按顺序启动组件：

```cpp
virtual Status Start(int timeoutSecs = WAIT_TIMEOUT_SECS) {
    RETURN_IF_NOT_OK(StartEtcdCluster());              // ① 启动ETCD集群
    RETURN_IF_NOT_OK(StartOBS());                      // ② 启动OBS（如果配置）
    RETURN_IF_NOT_OK(StartWorkers());                  // ③ 启动Worker进程
    RETURN_IF_NOT_OK(WaitUntilClusterReadyOrTimeout(timeoutSecs)); // ④ 等待集群就绪
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    return Status::OK();
}
```

##### ① ETCD 启动 

`StartEtcdCluster()` → `StartEtcdNode()`

```cpp
Status ExternalCluster::StartEtcdNode(int index) {
    // 1. 创建数据目录：./ds/<TestCase>/etcd_cluster/etcd0
    std::string dataDir = opts_.rootDir + "/etcd_cluster/etcd" + std::to_string(index);
    CreateDir(dataDir, true);
    
    // 2. 构造ETCD启动命令
    std::string etcdCmd = SearchPath("etcd") 
        + " -name etcd" + std::to_string(index)
        + " --data-dir " + dataDir
        + " --log-level error"
        + " --listen-client-urls " + clientUrl
        + " --advertise-client-urls " + clientUrl
        + " --listen-peer-urls " + serverUrl
        + " --initial-advertise-peer-urls " + serverUrl
        + " --initial-cluster " + clusterUrl
        + " --initial-cluster-token etcd-cluster";
    
    // 3. 启动ETCD进程
    auto etcdProcess = std::make_unique<EtcdProcess>(etcdCmd, opts_.etcdIpAddrs[index]);
    RETURN_IF_NOT_OK(etcdProcess->Start());
    etcdProcesses_.emplace_back(std::move(etcdProcess));
    
    return Status::OK();
}
```

然后调用 `WaitEtcdReadyOrTimeout()` 等待ETCD健康检查通过。

##### ③ Worker 启动

`StartWorkers()` → `StartWorker()`

```cpp
Status ExternalCluster::StartWorker(int index, const HostPort &address, std::string gFlag) {
    std::string cmd = WORKER_BIN_PATH;  // 指向编译好的worker二进制
    
    // 1. 创建Worker目录
    std::string rootDir = opts_.rootDir + "/worker" + std::to_string(index);
    std::string logDir = rootDir + "/log";
    std::string healthFile = rootDir + "/health";
    std::string spillDir = rootDir + "/spill";  // 如果启用spill
    
    // 2. 构造Worker启动命令（包含大量gflags参数）
    cmd += " -worker_address=" + opts_.workerConfigs[index].ToString()
        + " -unix_domain_socket_dir=" + opts_.socketDir
        + " -log_dir=" + logDir
        + " -v=" + std::to_string(opts_.vLogLevel)
        + " -health_check_path=" + healthFile
        + " -spill_directory=" + spillDir
        + " -enable_distributed_master=" + opts_.enableDistributedMaster
        + " -shared_memory_size_mb=4096"
        + " -authorization_enable=true"
        + " -ipc_through_shared_memory=false"
        + " " + opts_.workerGflagParams;  // 测试类配置的额外参数
    
    // 3. 添加ETCD地址
    cmd += " -etcd_address=" + GetEtcdAddrs();
    
    // 4. 启动Worker进程
    auto workerProcess = std::make_unique<WorkerProcess>(cmd, opts_.workerConfigs[index]);
    RETURN_IF_NOT_OK(workerProcess->Start());
    workerProcesses_[index].reset(workerProcess.release());
    
    return Status::OK();
}
```

##### ④ 等待集群就绪

`WaitUntilClusterReadyOrTimeout()` 会：

- 检查Worker的健康检查文件是否创建
- 检查Worker的RPC端口是否监听
- 超时时间默认为80秒

#### 6. **测试特定的 SetUp** 

`DevTestHelper::SetUp()` 在集群启动后执行：

```cpp
void SetUp() override {
    const char *ascend_root = std::getenv("ASCEND_HOME_PATH");
    if (ascend_root == nullptr) {
        // 如果没有NPU硬件，使用Mock
        BINEXPECT_CALL(AclDeviceManager::Instance, ())
            .WillRepeatedly(Return(&managerMock_));
    }
    ExternalClusterTest::SetUp();  // 调用父类SetUp启动集群
    
    // 初始化ACL（NPU运行时）
    DS_ASSERT_OK(AclDeviceManager::Instance()->aclInit(nullptr));
    DS_ASSERT_OK(AclDeviceManager::Instance()->aclrtSetDevice(deviceIdx_));
}
```

#### 关键点总结

1. **ETCD 启动位置**：在 [external_cluster.cpp:858-889](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/tests/st/cluster/external_cluster.cpp#L858-L889) 的 `StartEtcdNode()` 中，通过 `fork + exec` 启动 `etcd` 进程
2. **Worker 启动位置**：在 [external_cluster.cpp:991-1041](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/tests/st/cluster/external_cluster.cpp#L991-L1041) 的 `StartWorker()` 中，通过 `fork + exec` 启动 `ds_worker` 进程
3. **启动顺序**：
   - ETCD 先启动并等待就绪
   - Worker 后启动（依赖ETCD进行服务注册）
   - 所有组件就绪后才开始执行测试用例
4. **进程管理**：所有进程都通过 `Subprocess` 类管理，支持优雅关闭（SIGTERM）和强制关闭（SIGKILL）
5. **测试隔离**：每个测试用例都有独立的：
   - 数据目录（`./ds/<TestCaseName>.<TestName>/`）
   - Socket目录（`/tmp/<random>/`）
   - ETCD前缀（随机6字符）
   - 端口分配（动态选择空闲端口）

#### 测试入口

```c++
TEST_F(HeteroD2HTest, TestAllExist){
    std::vector<uint64_t> keyNums{ 450, 500 };  // 测试两轮：450个对象和500个对象
    std::shared_ptr<HeteroClient> client;
    InitAcl(0);                                  // 初始化NPU运行时（或Mock）
    InitTestHeteroClient(0, client);             // 创建HeteroClient，连接到Worker 0
    auto blkSz = 1024u, blksPerObj = 1u;        // 每个对象1个blob，每blob 1024字节

```

##### 生成测试Key

```c++
std::vector<std::string> inObjectKeys, failedKeys;
for (auto j = 0ul; j < numOfObjs; j++) {
    inObjectKeys.emplace_back(FormatString("key_%s", j));
}
// 生成key列表：["key_0", "key_1", ..., "key_449"] 或 ["key_0", ..., "key_499"]
```

##### 准备设备内存数据

```cpp
PrePareDevData(numOfObjs, blksPerObj, blkSz, devGetBlobList, devSetBlobList, 0);

// 1. 创建 swapOutBlobList（用于写入）
DevPtrQueue swapOutDataInfoQueue;
swapOutDataInfoQueue.Fill(numOfObjs, blksPerObj, DATA_TYPE_INT8, blkSz, deviceId);
// 为每个对象分配NPU HBM内存，填充字符'a'（默认）

// 2. 创建 swapInBlobList（用于读取验证）
DevPtrQueue resultDataInfoQueue;
resultDataInfoQueue.Fill(numOfObjs, blksPerObj, DATA_TYPE_INT8, blkSz, deviceId, 'b');
// 为每个对象分配NPU HBM内存，填充字符'b'

void Fill(uint32_t objectCount, uint32_t infoCount, DataType dataType, 
          uint32_t count, int32_t deviceIdx, char fillChar) {
    auto size = GetBytesFromDataType(dataType) * count;  // 1 * 1024 = 1024字节
    auto dataStr = std::string(size, fillChar);           // 创建填充字符串
    
    for (uint32_t i = 0; i < objectCount; i++) {          // 对每个对象
        std::vector<DataInfo> dataInfoList;
        for (uint32_t j = 0; j < infoCount; j++) {        // 对每个块
            void *devPtr = nullptr;
            // 在NPU HBM上分配内存
            AclDeviceManager::Instance()->MallocDeviceMemory(size, devPtr);
            // 将主机数据拷贝到设备内存（Host to Device）
            AclDeviceManager::Instance()->MemCopyH2D(devPtr, size, dataStr.data(), size);
            DataInfo info{ devPtr, dataType, count, size, deviceIdx };
            dataInfoList.push_back(std::move(info));
        }
        dataInfoQueue_.Push(std::move(dataInfoList));
    }
}

```

- `devSetBlobList`：450/500个对象，每个对象1个blob，每个blob 1024字节，内容全是 `'a'`
- `devGetBlobList`：450/500个对象，每个对象1个blob，每个blob 1024字节，内容全是 `'b'`

### RemoteH2D测试框架详细实现

 dev_object_hetero_rh2d_test.cpp

#### 集群配置阶段

```c++
void SetClusterSetupOptions(ExternalClusterOptions &opts) override
{
    opts.numWorkers = 2;  // 启动2个worker节点
    opts.workerGflagParams = 
        " -v=1 -authorization_enable=true -shared_memory_size_mb=4096 "
        "-enable_fallocate=false -arena_per_tenant=1 -client_dead_timeout_s=15";
    
    // 关键配置：为每个worker指定Remote H2D的设备ID
    opts.workerSpecifyGflagParams[0] += " -remote_h2d_device_ids=7 ";  // Worker 0使用设备7
    opts.workerSpecifyGflagParams[1] += " -remote_h2d_device_ids=5 ";  // Worker 1使用设备5
    
    opts.enableDistributedMaster = "false";  // 使用集中式Master模式（测试用）
    opts.numEtcd = 1;  // 启动1个ETCD实例
}

```

#### 测试环境初始化

```c++
void SetUp() override
{
    // 1. 检查是否有真实的NPU硬件环境
    const char *ascend_root = std::getenv("ASCEND_HOME_PATH");
    if (ascend_root == nullptr) {
        // 没有NPU硬件，使用Mock对象模拟ACL设备管理器
        BINEXPECT_CALL(AclDeviceManager::Instance, ()).WillRepeatedly([]() {
            return AclDeviceManagerMock::Instance();
        });
    }
    
    // 2. 从环境变量获取设备ID（默认为0）
    deviceId_ = GetDeviceIdFromEnv("DS_TEST_DEVICE_ID", deviceId_);
    LOG(INFO) << "Set deviceId to " << deviceId_;
    
    // 3. 初始化随机数生成器（用于测试数据生成）
    std::random_device rd;
    std::mt19937 gen(rd());
    gen_ = gen;
    
    // 4. 调用父类SetUp，启动集群（ETCD + 2个Workers）
    ExternalClusterTest::SetUp();
}

```

#### 客户端初始化

`InitTestDsClientForRemoteH2D()`

```c++
std::shared_ptr<DsClient> client1;
std::shared_ptr<DsClient> client2;
InitTestDsClientForRemoteH2D(0, client1);  // 连接到Worker 0
InitTestDsClientForRemoteH2D(1, client2);  // 连接到Worker 1

void InitTestDsClientForRemoteH2D(uint32_t workerIndex, std::shared_ptr<DsClient> &client)
{
    ConnectOptions connectOptions;
    const int32_t timeoutMs = 60000;
    
    // 1. 初始化连接选项（从集群获取Worker地址）
    InitConnectOpt(workerIndex, connectOptions, timeoutMs);
    
    // 2. 关键：启用Remote H2D功能
    connectOptions.enableRemoteH2D = true;
    
    // 3. 创建客户端并初始化
    client = std::make_shared<DsClient>(connectOptions);
    DS_ASSERT_OK(client->Init());
}

void InitConnectOpt(uint32_t workerIndex, ConnectOptions &connectOptions, 
                    int32_t timeoutMs = 60000, ...)
{
    HostPort workerAddress;
    // 从集群管理器获取Worker地址
    DS_ASSERT_OK(cluster_->GetWorkerAddr(workerIndex, workerAddress));
    
    // 配置连接参数
    connectOptions = { 
        .host = workerAddress.Host(),           // 如 "127.0.0.1"
        .port = workerAddress.Port(),           // 如 31501
        .connectTimeoutMs = timeoutMs 
    };
    
    // 设置认证密钥
    connectOptions.accessKey = "QTWAOYTTINDUT2QVKYUC";
    connectOptions.secretKey = "MFyfvK41ba2giqM7**********KGpownRZlmVmHc";
}
```

初始化后的状态：

client1：连接到Worker 0（127.0.0.1:31501），启用Remote H2D，使用设备7
client2：连接到Worker 1（127.0.0.1:31502），启用Remote H2D，使用设备5

#### 测试执行流程

```cpp
std::vector<size_t> numObjChoices = { 1, 5, 20u, 50u };        // 对象数量
std::vector<size_t> blkSzChoices = { 73*1024, 73*1024, 73*1024, 73*1024 };  // 每个块73KB
const size_t blksPerObj = 31;  // 每个对象31个块（默认参数）
int loopsNum = 5;              // 每组测试循环5次（默认参数）

void RunMGetH2DTest(const std::shared_ptr<DsClient> &client1,
                    const std::shared_ptr<DsClient> &client2,
                    const std::vector<size_t> &numObjChoices,
                    const std::vector<size_t> &blkSzChoices, 
                    size_t deviceId,
                    const size_t blksPerObj = 31, 
                    int loopsNum = 5)
{
    // 外层循环：遍历不同的测试规模
    for (size_t vecIdx = 0; vecIdx < numObjChoices.size(); vecIdx++) {
        auto blkSz = blkSzChoices[vecIdx];      // 块大小：73KB
        auto numOfObjs = numObjChoices[vecIdx];  // 对象数量：1, 5, 20, 50
        
        // ========== 阶段1：准备接收数据的设备内存 ==========
        std::vector<DeviceBlobList> setBlobListUseless;
        std::vector<DeviceBlobList> getBlobList;
        PrePareDevData(numOfObjs, blksPerObj, blkSz, 
                      setBlobListUseless, getBlobList, deviceId);

```

**内存分配示例**（以numOfObjs=5, blksPerObj=31为例）：

- 在NPU设备0上分配：5个对象 × 31个块 × 73KB = 约11.3MB HBM内存
- 每个块的指针存储在 `getBlobList[i].blobs[j].pointer`

```c++
        // ========== 阶段2：生成对象ID ==========
        std::vector<std::string> inObjectIds;
        for (auto i = 0ul; i < numOfObjs; i++) {
            inObjectIds.emplace_back(GetStringUuid());  // 生成UUID作为对象ID
        }
        
        // ========== 阶段3：定义验证函数 ==========
        auto verifyFunc = [&](std::vector<std::vector<std::string>> &verifyList) {
            for (size_t j = 0; j < numOfObjs; j++) {
                for (size_t k = 0; k < blksPerObj; k++) {
                    LOG(INFO) << "Check object " << j << ", blob " << k;
                    // 从设备内存拷贝到主机内存，比对内容
                    CheckDevPtrContent(getBlobList[j].blobs[k].pointer, 
                                      getBlobList[j].blobs[k].size, 
                                      verifyList[j][k]);
                }
            }
        };
        
        // ========== 阶段4：循环测试（默认5次） ==========
        for (int i = 0; i < loopsNum; i++) {
            // 4.1 准备随机测试数据
            std::vector<DeviceBlobList> setBlobList;
            std::vector<std::vector<std::string>> verifyList;
            PrePareRandomData(numOfObjs, blksPerObj, blkSz, 
                            deviceId, setBlobList, verifyList);
            // 4.2 【核心操作1】MSetD2H：将设备数据存储到系统
            // client1连接到Worker 0，将NPU设备0上的数据存储到Worker 0
            DS_ASSERT_OK(client1->Hetero()->MSetD2H(inObjectIds, setBlobList));
            
            // 4.3 【核心操作2】MGetH2D：从系统获取数据到设备
            // client2连接到Worker 1，从Worker 0获取数据到NPU设备0
            std::vector<std::string> failedList;
            DS_ASSERT_OK(client2->Hetero()->MGetH2D(inObjectIds, getBlobList, 
                                                    failedList, DEFAULT_GET_TIMEOUT));
            ASSERT_TRUE(failedList.empty());  // 确保所有对象都成功获取
            
            // 4.4 验证数据正确性
            verifyFunc(verifyList);
            
            // 4.5 清理：删除对象
            DS_ASSERT_OK(client1->Hetero()->Delete(inObjectIds, failedList));
            ASSERT_TRUE(failedList.empty());
        }
    }
}


```





## 预期计划



在实现`DevMGet`和`DevMSet`接口后开始开发，预计2天时间写完cuda算子和接口代码，1天时间调通测试

比较GPU性能测试与NPU的异同点并且分析路径优化

接下来实现GPU版本的RH2D



## NPU RH2D

Worker创建共享内存

```c++
Status MemMmap::Initialize(uint64_t size, bool populate, bool hugepage){
    Status rc = SetupFileMapping(size, flags, true);
    if (rc.IsOk()) {
        // If urma or rdma is enabled, register the memory.
        RETURN_IF_NOT_OK(RegisterFastTransportMemory(pointer_, mmapSize_));
        // If Remote H2D is enabled, pin and register the npu memory
        RETURN_IF_NOT_OK(RegisterHostMemory(pointer_, mmapSize_));
    }

}
```

`RegisterHostMemory` 最终调用 RemoteH2DManager::RegisterHostMemory：

```cpp
// Pin the mmaped memory so it can be registered to NPU device.
mlock(data, dataSize);  // 锁定物理页

// Register Host Memory on all allowed devices
for (const int32_t &devId : workerDeviceIds_) {
    // 调用 ACL API 注册主机内存到 NPU
    acl::AclDeviceManager::Instance()->DSP2PRegisterHostMem(
        data, dataSize, &segmentInfo, permissions
    );
    
    // 保存 segment info
    hostSegmentMap_[devId][castedData] = hostSegment;
}
```



### 数据结构

#### `HcclRootInfo` — 通信建连凭证

```c++
// cann_types.h:137
const uint32_t HCCL_ROOT_INFO_BYTES = 4108;
typedef struct HcclRootInfoDef {
    char internal[4108];   // 4108 字节的不透明数据
} HcclRootInfo;

```

HCCL 库生成的一个"连接令牌"。类似于 TCP 中的 IP:Port，但这里是 NPU P2P 通信的建连信息。

1. Worker NPU 调用 `DSP2PGetRootInfo(&rootInfo)` 生成一个 rootInfo
2. 把这个 rootInfo 通过 RPC 发给 Client
3. 双方各自调用 `DSP2PCommInitRootInfo(&rootInfo, ...)` 建立 P2P 连接

#### `P2pSegmentInfo` — 内存段注册凭证

```cpp
// p2phccl_types.h:60
const uint32_t P2P_SEGMENT_INFO_BYTES = 48;
typedef struct P2pSegmentInfoDef {
    char internal[48];     // 48 字节的不透明数据
} P2pSegmentInfo;
```

**是什么**：Worker 把主机内存注册到 NPU 后，NPU 返回的一个"内存段标识"。类似于 RDMA 中的 Memory Region Key (rkey)。

**怎么用**：

1. Worker 调用 `DSP2PRegisterHostMem(data, size, &segmentInfo, ...)` 注册内存，得到 segmentInfo
2. 把 segmentInfo 发给 Client
3. Client 调用 `DSP2PImportHostSegment(segmentInfo)` 导入这个远程内存段

**为什么是不透明的**：这些是硬件驱动内部的数据，包含物理地址、RDMA key 等硬件相关信息，应用层不需要也不应该知道细节。

#### `RemoteHostSegmentPb` — 远程内存段描述

```protobuf
// utils.proto:40
message RemoteHostSegmentPb {
  bytes  name            = 1;   // P2pSegmentInfo 的序列化（48字节）
  uint64 seg_va          = 2;   // 内存段的虚拟地址（Worker 端）
  uint64 seg_len         = 3;   // 内存段总长度
  uint64 seg_data_offset = 4;   // 数据区在段内的起始偏移
}
```

**是什么**：描述 Worker 端一块已注册的主机内存段。

**为什么需要这些字段**：

- `name`：就是 `P2pSegmentInfo.internal` 的序列化，Client 需要它来 Import 这个远程段
- `seg_va`：Worker 端的虚拟地址，Client 的 NPU 需要知道从哪个地址开始读
- `seg_len`：段总长度，用于边界检查
- `seg_data_offset`：共享内存段里不全是数据，前面有元数据头，这个偏移指向实际数据的起始位置

Worker 端填充逻辑在 [remote_h2d_manager.cpp:315-328](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/src/datasystem/common/rdma/npu/remote_h2d_manager.cpp#L315-L328)：

```cpp
Status RemoteH2DManager::FillSegmentInfo(...) {
    auto &segInfo = accessor.entry->data[key]->segmentInfo;
    segmentPb.set_name(string(begin(segInfo.internal), end(segInfo.internal)));  // 48字节
    segmentPb.set_seg_va(key);              // key 就是内存地址
    segmentPb.set_seg_len(segLen);
    segmentPb.set_seg_data_offset(segDataOffset);
}
```

#### `RemoteH2DRootInfoPb` — P2P 建连凭证的传输形式

```protobuf
// utils.proto:47
message RemoteH2DRootInfoPb {
  bytes internal = 1;   // HcclRootInfo 的序列化（4108字节）
}
```

**是什么**：就是 `HcclRootInfo` 的 protobuf 包装，方便通过 RPC 传输。

#### `RemoteH2DDataInfoPb` — 数据在段内的位置

```protobuf
// utils.proto:51
message RemoteH2DDataInfoPb {
  uint64          offset = 1;   // 第一个 blob 在数据区内的偏移
  repeated uint64 sizes  = 2;   // 每个 blob 的大小
}
```

**是什么**：一个对象可能包含多个 blob（比如 KVCache 的多个 layer），这个结构描述每个 blob 的大小。

**为什么需要**：Client 端需要知道从远程内存的哪个位置读多少数据，才能正确地 scatter 到本地 NPU 的多个目标地址。

Worker 端填充逻辑在 [worker_worker_oc_service_impl.cpp:414-432](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/src/datasystem/worker/object_cache/worker_worker_oc_service_impl.cpp#L414-L432)：

```cpp
// 从共享内存中读取 blob 布局信息
uint64_t *dataPtr = reinterpret_cast<uint64_t *>(shmUnit->GetPointer() + metadataSize);
uint64_t sz = *dataPtr;           // blob 数量
dataPtr++;
uint64_t firstOffset = *dataPtr;  // 第一个 blob 的偏移
dataInfoPb->set_offset(firstOffset);

for (uint64_t i = 0; i < sz; i++) {
    uint64_t offsetX = *dataPtr;
    dataPtr++;
    uint64_t offsetY = *dataPtr;
    dataInfoPb->add_sizes(offsetY - offsetX);  // 每个 blob 的大小 = 下一个偏移 - 当前偏移
}
```

#### `RemoteH2DHostInfo` — 三合一打包

```cpp
// remote_h2d_manager.h:41
struct RemoteH2DHostInfo {
    RemoteHostSegmentPb segmentInfo;   // 内存段描述
    RemoteH2DRootInfoPb rootInfo;      // 建连凭证
    RemoteH2DDataInfoPb dataInfo;      // 数据位置
};
```

**是什么**：把上面三个 protobuf 结构打包在一起。Client 拿到一个 `RemoteH2DHostInfo`，就拥有了从远程 Worker 读取数据所需的全部信息。

**存储位置**：挂在 `ObjectInterface` 上，按 `clientCommId` 索引：

```cpp
// object_base.h:44
using RemoteH2DHostInfoMap = tbb::concurrent_hash_map<
    std::string,                          // key: clientCommId（每个 Client 连接的唯一标识）
    std::shared_ptr<RemoteH2DHostInfo>    // value: 该 Client 对应的远程内存信息
>;
```

**为什么按 clientCommId 索引**：同一个对象可能被多个 Client 读取，每个 Client 有自己的 P2P 连接（不同的 rootInfo），所以需要按 Client 区分。

#### `HostSegment` — Worker 端的内存段记录

```cpp
// remote_h2d_manager.h:47
struct HostSegment {
    std::byte *data;                    // 内存段的起始地址
    std::uint64_t dataSize;             // 内存段大小
    P2pSegmentInfo segmentInfo;         // NPU 注册后返回的凭证（48字节不透明数据）
    P2pSegmentPermissions permissions;  // 读写权限
};
```

**是什么**：Worker 端记录"我注册了哪些主机内存到 NPU"。

**为什么需要**：Worker 需要在后续请求中查找已注册的内存段，把 `segmentInfo` 填入 RPC 响应发给 Client。

#### `HostSegmentMap` — Worker 端的内存段索引

```cpp
// remote_h2d_manager.h:63
using HostSegmentMap = LockMap<
    uint64_t,                                              // key: devId（NPU 设备号）
    std::unordered_map<uint64_t, shared_ptr<HostSegment>>  // value: 内存地址 → HostSegment
>;
```

**结构**：两层索引

```
HostSegmentMap
├── devId=0 (NPU 0)
│   ├── 0x7f0000000000 → HostSegment { data, size, segmentInfo, ... }
│   └── 0x7f0010000000 → HostSegment { data, size, segmentInfo, ... }
├── devId=1 (NPU 1)
│   ├── 0x7f0000000000 → HostSegment { ... }  // 同一块内存，注册到不同 NPU
│   └── 0x7f0010000000 → HostSegment { ... }
...
```

**为什么是两层**：同一块主机内存会被注册到 Worker 上的**每个 NPU**（见 `RegisterHostMemory` 中的 `for (const int32_t &devId : workerDeviceIds_)` 循环）。不同 NPU 注册同一块内存会得到不同的 `P2pSegmentInfo`，所以需要按 devId 分开存。

#### `RemoteSegmentMap` — Client 端的已导入段记录

```cpp
// remote_h2d_manager.h:64
using RemoteSegmentMap = LockMap<
    std::string,                    // key: segmentInfo 的序列化（name 字段）
    std::shared_ptr<HostSegment>    // value: 导入记录（实际 data 为 nullptr，仅做去重）
>;
```

**是什么**：Client 端记录"我已经导入了哪些远程内存段"，避免重复导入。

#### `RemoteH2DContext` — P2P 连接上下文

```cpp
// remote_h2d_manager.h:66
struct RemoteH2DContext {
    P2PComm p2pComm = nullptr;                    // HCCL P2P 通信句柄
    HcclRootInfo rootInfo;                         // 建连凭证
    std::atomic<InitState> initialized;            // 连接状态
    WaitPost waitPost;                             // 等待连接建立完成
    std::shared_ptr<aclrtStream> stream{ nullptr }; // NPU 执行流
    std::mutex mutex;                              // 线程安全
    int32_t devId;                                 // 使用的 NPU 设备号
};
```

**是什么**：一个 P2P 连接的完整上下文。Worker 端和 Client 端各自维护一个。

**为什么需要 `waitPost`**：P2P 建连是异步的（Worker 端在线程池中执行），ScatterBatch 前需要等连接建立完成。

#### `CommunicatorMap` — P2P 连接索引

```cpp
// remote_h2d_manager.h:79
using CommunicatorMap = LockMap<
    std::string,                          // key: Worker 端用 clientCommId，Client 端用 rootInfo 序列化
    std::shared_ptr<RemoteH2DContext>      // value: 连接上下文
>;
```

### 整体关系图

![remote_h2d_data_transfer](assets/remote_h2d_data_transfer.png)



### 为什么这样设计

核心原因是 **P2P 通信需要两端协商**：

1. **建连需要双方参与**：Worker 生成 rootInfo → 发给 Client → 双方各自 Init → 连接建立。这就是为什么需要 `HcclRootInfo` / `RemoteH2DRootInfoPb`。
2. **内存访问需要注册+导入**：Worker 注册内存得到凭证 → 发给 Client → Client 导入凭证 → 才能访问。这就是为什么需要 `P2pSegmentInfo` / `RemoteHostSegmentPb`。这和 RDMA 的 Memory Region 注册机制是一样的道理。
3. **数据位置需要精确描述**：一个对象在共享内存中的布局（多个 blob 的偏移和大小）需要告诉 Client，Client 才能正确地 scatter 到 NPU 上的多个目标地址。这就是 `RemoteH2DDataInfoPb` 的作用。
4. **需要缓存和去重**：连接和内存段注册都是昂贵操作，所以用 `CommunicatorMap`、`HostSegmentMap`、`RemoteSegmentMap` 做缓存，避免重复建连和重复注册/导入。

















## Yuanrong系统启动时序

```c++
用户输入: dscli start -w --worker_address "127.0.0.1:31501" --etcd_address "127.0.0.1:2379"
│
├─ [Python] command.py:main()
│   ├─ argparse 解析 → "start" 子命令
│   └─ start.py:Command.run()
│       ├─ parse_cli_args() → {"worker_address": ..., "etcd_address": ...}
│       ├─ fill_params()    → 合并 worker_config.json 默认值
│       ├─ build_command()  → [datasystem_worker, --worker_address=..., --etcd_address=..., ...]
│       └─ subprocess.Popen() 启动 C++ 进程
│           └─ 轮询 ready_check_path 文件（每秒一次，最多 90 秒）
│
├─ [C++] worker_main.cpp:main()
│   ├─ ParseCommandLineFlags()          ← gflags 解析
│   ├─ 信号处理 / 日志 / 密钥 / 禁用 THP
│   ├─ WorkerOCServer 构造
│   ├─ PreInitRocksDB()
│   │
│   ├─ worker.Init()
│   │   ├─ 字符串池 / AK-SK / RPC 认证
│   │   ├─ Allocator::Init()            ← shm_open + mmap 共享内存
│   │   ├─ CommonServer::Init()         ← 创建事件循环 + TCP 端点
│   │   ├─ RDMA/URMA 初始化（可选）
│   │   ├─ EtcdStore::Init()            ← gRPC 连接 ETCD
│   │   ├─ ConstructClusterInfo()       ← 从 ETCD 获取集群状态
│   │   ├─ EtcdClusterManager::Init()   ← 注册节点 + 哈希环 + watch
│   │   ├─ CreateAllServices()          ← 创建 Master + Worker RPC 服务
│   │   └─ InitializeAllServices()      ← 初始化并注册到 RPC builder
│   │
│   ├─ worker.Start()
│   │   ├─ etcdCM_->SetWorkerReady()    ← ETCD 标记 Ready
│   │   ├─ CommonServer::Start()        ← ZMQ bind + 启动 RPC 事件循环
│   │   ├─ ReadinessProbe()
│   │   │   ├─ WaitForServiceReady()
│   │   │   └─ 创建 ready_check_path 文件  ← ★ Python 层检测到此文件，打印成功
│   │   └─ 资源指标采集启动
│   │
│   └─ 主循环: wait(g_termSignalCv) ← 等待 SIGINT/SIGTERM
│       ├─ 每秒: 检查终止信号 / hang 检测 / perf tick
│       └─ 收到信号 → PreShutDown() + Shutdown()
│
└─ [Python] 检测到 ready 文件 → 打印 "[  OK  ] Start worker service @ 127.0.0.1:31501 success"

```

