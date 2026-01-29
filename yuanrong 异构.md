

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

在`DeviceDataCreate`的入参里bufferList是空的vector，`ObjectClientImpl::MultiCreate`会向bufferList依次填充刚刚初始化的Buffer结构体，含有`ObjectBufferInfo`并且会调用Buffer::CreateBuffer方法分配真正的内存地址空间。Buffer结构体本身并不占有一段内存空间，而是ObjectBufferInfo里的指针指向这块区域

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
Status ObjectClientImpl::GetAvailableWorkerApi(std::shared_ptr<IClientWorkerApi> &workerApi)
{
    WorkerNode id = currentNode_;
    workerApi = workerApi_[id];
    if (workerApi == nullptr) {
        workerApi = workerApi_[LOCAL_WORKER];
        return CheckConnection();
    }
    return CheckConnection(id);
}
```

当发生故障是，会调用SwitchWorkerNode() 切换到下一个备用节点，更新 currentNode_ 原子变量，后续所有请求自动路由到新的 Worker，如果主 Worker 恢复，可以通过 TrySwitchBackToLocalWorker() 切回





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

实现方式：传统的GPU拷贝实现是`cudaMemcpyAsync`，使用GPU Direct storage技术的拷贝实现是`cuFileWrite`和`cuFileRead`。计划直接用GPU Direct storage技术，可以配置为兼容模式，当硬件不支持时会退化为前者，此时打印日志记录一下启动兼容模式。

核心成员：

- `vector<cudaStream_t>`：CUDA stream 池
- `maxBatchSize_: size_t`：批量拷贝优化参数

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



