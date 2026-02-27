## RemoteH2D实现原理

### 准备工作：提前在主机上注册内存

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
>         auto hostInfo = std::make_shared<RemoteH2DHostInfo>();
>         hostInfo->segmentInfo = std::move(subResp.remote_host_segment());
>         hostInfo->rootInfo = std::move(subResp.root_info());
>         hostInfo->dataInfo = std::move(subResp.data_info());
>         objectKV.GetObjEntry()->SetRemoteHostInfo(*objectKV.commId_, hostInfo);
>     }
> }
> ```
>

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

1. Worker NPU 调用 `DSP2PGetRootInfo(&rootInfo)` 生成一个 rootInfo，
2. 把这个 rootInfo 通过 RPC 发给 Client
3. Client测调用 `DSP2PCommInitRootInfo(&rootInfo, ...)` 建立 P2P 连接

> 对应的抽象数据结构：src/datasystem/common/device/device_manager_base.h
>
> /**
>
>  \* @brief Root info structure for collective communication initialization
>
>  \* @note Size is 4108 bytes to accommodate both HCCL (4108) and NCCL (128) requirements
>
>  */
>
> struct CommRootInfo {
>
>   char data[4108];
>
> };
>
> 对于GPU，这里是
>
> \#define NCCL_UNIQUE_ID_BYTES 128
>
> typedef struct { char internal[NCCL_UNIQUE_ID_BYTES]; } ncclUniqueId;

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

实际实现在third_party/P2P-Transfer/source/p2p.cpp的P2PRegisterHostMem函数中，可以看到internal数据实际上是`P2PSegmentHandle`

```c++
struct P2PSegmentHandle {
    uint64_t size;              // 8B  注册内存段的大小
    void *devPtr;               // 8B  NPU 设备侧映射地址（aclrtHostRegister 返回）
    void *ddrPtr;               // 8B  Host DDR 原始地址
    uint32_t rKey;              // 4B  RDMA Remote Key
    union hccp_ip_addr ipAddr;  // 4B  注册方的 IPv4 地址
};                              // 共 32B（加上对齐可能到 40B，48B 有余量）

P2PSegmentHandle segmentHandle;
CHECK_STATUS_HCCL(rdmaDev->getSegmentHandle(hostBuf, segmentHandle));
errno_t err = memcpy_s(segmentInfo->internal, P2P_SEGMENT_INFO_BYTES, &segmentHandle, sizeof(segmentHandle));
```



> 对应的抽象数据结构：src/datasystem/common/device/device_manager_base.h
>
> /**
>
> \* @brief P2P segment info structure (device-agnostic)
>
> */
>
> struct P2pSegmentBase {
>
> ​	char data[P2P_SEGMENT_INFO_SIZE];
>
> };
>
> GPU版本实现：外层 `P2pSegmentInfo` 完全可以复用，内部 `P2PSegmentHandle` 需要把 `hccp_ip_addr`(4B) 换成 `ibv_gid`(16B)，其余字段语义一致直接复用。

#### `RemoteHostSegmentPb` — 远程内存段描述

```protobuf
// utils.proto:40
message RemoteHostSegmentPb {
  bytes  name            = 1;   // P2pSegmentInfo 的序列化（48字节）
  uint64 seg_va          = 2;   // 内存段的虚拟地址（Worker 端）
  uint64 seg_len         = 3;   // 内存段总长度
  uint64 seg_data_offset = 4;   // 数据区在段内的起始偏移，
}
```

**是什么**：描述 Worker 端一块已注册的主机内存段。

**为什么需要这些字段**：

- `name`：就是 `P2pSegmentInfo.internal` 的序列化，Client 需要它来 Import 这个远程段
- `seg_va`：Worker 端的虚拟地址，Client 的 NPU 需要知道从哪个地址开始读，其值` = `Arena 基地址` = `P2PSegmentHandle.ddrPtr
- `seg_len`：段总长度，用于边界检查
- `seg_data_offset`：对象在Arena内的偏移 + metadata大小，即`shmUnit->GetOffset() + metadataSize`，每一个Object都有一段存储futex的metadata。seg_data_offset直接指向数据区的起始位置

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

Receiver 侧计算 RDMA 读取地址时：

```cpp
entry.ddrBuf = seg.seg_va() + seg.seg_data_offset() + hostDataInfo.offset();
//           = Arena基地址   + (对象偏移 + metadata大小) + blob偏移
//           = 直接指向远端内存中某个 blob 的实际数据位置
```

data frame 内部布局：

```
|<----------------------- data frame ----------------------->|
| count | off_0 | off_1 | ... | off_n | blob_0 | blob_1 |...|
|  8B   |  8B   |  8B   |     |  8B   | 实际数据              |
^                               	  ^
seg_data_offset 指向这里          hostDataInfo.offset() 指向这里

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

**为什么要用Map存起来**：Client 一次 MGet 可能请求 N 个 key，其中一些在本地，一些在不同的远程 Worker 上。Worker A 并发地向多个远程 Worker 发起请求，响应异步到达。RemoteH2DHostInfoMap 就是这些异步响应的**汇聚点**：

- 每个远程响应到达时，往 map 里写一条（按 `clientCommId` 索引）
- 所有对象都 ready 后，统一从 map 里读出来，组装成一个批量响应返回给 Client
- 如果某个远程响应还没到，`MarkSuccessImpl` 返回 `K_TRY_AGAIN`，等下次再检查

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

Client 端记录"我已经导入了哪些远程内存段"，避免重复导入。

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

> 兼容GPU的重新设计：
>
> ```c++
> enum class RemoteH2DBackend : uint8_t { UNKNOWN = 0, NPU = 1, GPU = 2 };
> struct RemoteH2DContext {
>     enum InitState : uint32_t { UNINITIALIZED = 0, INITIALIZING, INITIALIZED, FAILED };
>     std::atomic<InitState> initialized{UNINITIALIZED};
>     WaitPost waitPost;
>     std::mutex mutex;
>     int32_t devId{-1};
> 
>     RemoteH2DBackend backend{RemoteH2DBackend::UNKNOWN}; // 一开始是UNKNOWN，当确定好机器是NPU还是GPU后填入值
>     std::shared_ptr<IRemoteH2DSession> session{nullptr};
>     Status lastError{Status::OK()};
> };
> 
> class IRemoteH2DSession {
> public:
>     virtual ~IRemoteH2DSession() = default;
> };
> 
> struct NpuRemoteH2DSession final : public IRemoteH2DSession {
>     P2PComm p2pComm{nullptr};
>     HcclRootInfo rootInfo{};
>     std::shared_ptr<aclrtStream> stream{nullptr};
>     ~NpuRemoteH2DSession() override; // destroy comm/stream
> };
> 
> // 下面暂时还不确定数据结构怎么设计，到时候写代码需要用到什么再填
> struct GpuUcxRemoteH2DSession final : public IRemoteH2DSession {
>     std::string remoteWorkerAddr;
>     void *endpoint{nullptr};         // type-erased UCP endpoint handle
>     std::shared_ptr<cudaStream_t> stream{nullptr};
>     ~GpuUcxRemoteH2DSession() override; // release endpoint/stream
> };
> ```

#### `CommunicatorMap` — P2P 连接索引

```cpp
// remote_h2d_manager.h:79
using CommunicatorMap = LockMap<
    std::string,                          // key: Worker 端用 clientCommId，Client 端用 rootInfo 序列化
    std::shared_ptr<RemoteH2DContext>      // value: 连接上下文
>;
```

#### `P2pScatterEntry`

Scatter 的本质：一对多的内存搬运

Scatter 的核心数据结构是 `P2pScatterEntry`，定义在 [p2phccl_types.h:71-77](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/src/datasystem/common/device/ascend/p2phccl_types.h#L71-L77)：

```cpp
typedef struct P2pScatterEntry {
    void *ddrBuf;           // 源：远端 Host 内存的起始地址（连续的一整块）
    void **dstBufs;         // 目标：本地 NPU 上多个不连续的设备内存地址
    uint64_t *counts;       // 每个目标 buffer 的大小（字节）
    HcclDataType dataType;  // 数据类型，这里固定用 UINT8（按字节搬）
    uint32_t numEl;         // 目标 buffer 的个数
} P2pScatterEntry;
```

它描述的操作是：从远端 Host 上一块连续内存，按顺序切分成 N 段，分别搬到本地 NPU 上 N 个不同的设备地址。



```
远端 Host 内存 (ddrBuf, 连续)
┌──────────┬──────────┬──────────┐
│  blob 0  │  blob 1  │  blob 2  │
│ counts[0]│ counts[1]│ counts[2]│
└────┬─────┴────┬─────┴────┬─────┘
     │          │          │
     ▼          ▼          ▼
 dstBufs[0] dstBufs[1] dstBufs[2]   ← 本地 NPU HBM（不连续）
```



## RemoteH2D 用到的全部 P2P 接口

P2P-Transfer 库虽然内部实现复杂（RdmaQp、RdmaSocket、FFTS 等），但它对外暴露的接口其实很精简。整个 [p2p.h](vscode-webview://1ipm2j07pkte3li8f606hb80gdunnndm7jtgjbt8oq88uju9r3g8/third_party/P2P-Transfer/include/p2p.h) 就是全部的公开 API。

`RemoteH2DManager` 实际调用的只有以下 **6 个**：

### 1. `P2PGetRootInfo` — 生成连接信息

```cpp
HcclResult P2PGetRootInfo(HcclRootInfo *rootInfo);
```

这是 Worker 侧先调用的，做了三件事：

1. 创建 `P2PCommunicator(true)`（isRoot=true），构造时生成一个随机的 64 字节 `identifier` 作为连接凭证
2. `StartRoot()` → `CreateServer()` — 在本机 IP 上找一个可用端口，启动 TCP 监听
3. 把 `{ip, port, identifier}` 打包成 `P2PRootHandle`，序列化写入 `HcclRootInfo.internal`（一个 4108 字节的 opaque buffer），同时把这个 communicator 存入 `commManager` 的 `unboundRootComms` 表

此时 Root 侧的 TCP Server 已经在监听，等待 Client 连接。`HcclRootInfo` 会通过 RPC（protobuf `RemoteH2DRootInfoPb`）传给 Client 侧。



GPU 等价：生成一个包含本机 IP、端口、GID 等信息的连接描述符。如果用标准 verbs，就是交换 QP number + GID + LID。

### 2. `P2PCommInitRootInfo` — 建立连接

```cpp
HcclResult P2PCommInitRootInfo(const HcclRootInfo *rootInfo, P2pKind kind, 
                                P2pLink link, P2PComm *comm);
```

双方各调一次（Worker 传 `P2P_SENDER`，Client 传 `P2P_RECEIVER`）。通过`std::shared_ptr<P2PCommunicator> p2pComm = commManager.getAndRemoveUnboundCommunicator(identifier);`这个identifier查找，有没有预存的communicator 来自动区分角色。这种设计让上层调用方（datasystem 的 `RemoteH2DManager`）不需要区分 Root/Client 的初始化逻辑，统一调一个接口就行。

之后双方都走到 `EstablishConnection`，Root 侧执行 `AcceptClient()`，Client 侧执行 `ConnectServer()`，完成 TCP 认证和 RDMA 参数交换。channelType写死了为`P2PCommChannelType::P2P_COMM_RDMA`，此时会分别初始化`RoceReceiver`和`RoceSender`

> `RoceReceiver`和`RoceSender`完全为NPU特供的结构体
>
> RoceReceiver / RoceSender
>   ├── RdmaQp      → ra_qp_create_with_attrs(), rtRDMADBSend()  (华为私有 RA API)
>   ├── RdmaDev     → ra_rdev_init_v2(), ra_register_mr()
>   ├── RdmaSocket  → ra_socket_init(), hccp_ip_addr
>   ├── RdmaNotify  → rtNotifyCreate/Record/Wait  (昇腾 Runtime)
>   ├── P2PMem      → aclrtMalloc(), rtIpcSetMemoryName()  (ACL)
>   └── DispatcherFFTS → rtFftsPlusSqe_t, 芯片级门铃地址  (910B/910C 硬件特有)
>
> - 整个 RDMA 层用的是华为自己的 `ra_*` API（定义在 `external/ra.h`），**不是** 标准的 `libibverbs`（`ibv_post_send` 等）。虽然结构体名字模仿了 ibverbs（比如 `ibv_qp_cap`），但都是本地重新定义的
> - 同步机制用的是 `rtNotify_t`（昇腾 Runtime 的 NPU 侧信号量），不是标准的 CQ/WC
> - FFTS 调度器直接操作芯片级门铃地址

内部完成 RDMA Socket 连接、QP 创建、内存缓冲区分配、Notify 交换等所有初始化。



GPU 等价：创建 `ibv_qp`、交换 QP 信息、modify QP 到 RTS 状态、分配中间缓冲区并注册 MR。

在 third_party/P2P-Transfer/include/communicator/CommChannel.h路径下的`ReceiveChannel`/`SendChannel` 这层接口下面重新实现一套：

```c++
class ReceiveChannel {
    virtual Status Initialize(TCPObjectClient *client, TCPObjectServer *server) = 0;
    virtual Status Receive(void **dstPtrs, uint64_t* sizes, uint32_t count, aclrtStream stream) = 0;
    virtual Status Read(P2PIScatterEntry* entries, uint32_t batchSize, aclrtStream stream) = 0;
};

```

`GpuRoceReceiver : public ReceiveChannel`，内部用 libibverbs + GPUDirect RDMA。但有两个问题：

1. 接口签名里的 `aclrtStream` 需要泛化成设备无关的 stream 类型（或者用模板/type-erase）
2. TCP 控制面（握手、QP 参数交换）可以复用，但交换的内容完全不同 — NPU 交换的是 RA 的 QP info，GPU 要交换的是 ibverbs 的 `gid`、`lid`、`qp_num`、`rkey`

| 层次         | NPU 当前实现                  | GPU 需要的实现                          |
| ------------ | ----------------------------- | --------------------------------------- |
| RDMA 动词    | `ra_send_wr()`                | `ibv_post_send()` (libibverbs)          |
| 内存注册     | `ra_register_mr()` + ACL      | `ibv_reg_mr()` + `cuMemAlloc` + GDR pin |
| 同步         | `rtNotify` (NPU 侧硬件信号量) | CUDA event + CQ polling                 |
| 设备内存拷贝 | FFTS (SDMA 批量提交)          | `cudaMemcpyAsync`                       |
| QP 管理      | `ra_qp_create_with_attrs()`   | `ibv_create_qp()` + `rdma_cm`           |



### 3. `P2PRegisterHostMem` — 注册本地主机内存

```cpp
HcclResult P2PRegisterHostMem(void *hostBuf, uint64_t size, 
                               P2pSegmentInfo *segmentInfo,
                               P2pSegmentPermissions permissions);
```

Worker 启动时调用，把共享内存注册到 RDMA 子系统。返回 48 字节的 `segmentInfo`（包含 rkey、设备映射地址等）。

GPU 等价：`cudaHostRegister()` 锁页 + `ibv_reg_mr()` 注册到 RDMA PD，拿到 rkey。

### 4. `P2PImportHostSegment` — 导入远程内存段

```cpp
HcclResult P2PImportHostSegment(P2pSegmentInfo segmentInfo);
```

Client 侧调用，把 Worker 传来的 `segmentInfo` 注册到本地 RDMA 子系统，使本地 QP 能寻址远程内存。

GPU 等价：把远程的 rkey + remote_addr 存到本地的映射表中（标准 verbs 不需要显式 import，只要有 rkey 就能直接 RDMA READ）。

### 5. `P2PScatterBatchFromRemoteHostMem` — 执行数据传输

```cpp
HcclResult P2PScatterBatchFromRemoteHostMem(P2pScatterEntry *entries, 
                                             uint32_t batchSize,
                                             P2PComm comm, aclrtStream stream);
```

Client 侧调用，批量执行 RDMA READ + D2D scatter。这是整个链路中最核心、最复杂的一个。

GPU 等价：循环执行 `ibv_post_send(IBV_WR_RDMA_READ)` 读到 GPU 中间缓冲区，然后 `cudaMemcpyAsync(D2D)` scatter 到最终地址。

### 6. `P2PCommDestroy` — 销毁连接

```cpp
HcclResult P2PCommDestroy(P2PComm comm);
```

清理资源。GPU 等价：`ibv_destroy_qp()` + `ibv_dereg_mr()` + `ibv_dealloc_pd()` + 释放缓冲区。



**疑问：上述GPU的举例都是通过libibverbs API，需要从头重新写，UCX 提供了更高层次的抽象，而且项目里有UCX的一些代码，我们是采用libibverbs实现还是UCX实现？ai推荐是使用UCX。可能需要着重学习一下再考虑具体怎么实现**



## Proto层修改

当要拉取Remote的时候，Remote要P2PGetRootInfo生成连接信息，local需要告诉Remote这个时候是生成NPU还是GPU的，因此要修改GetObjectRemoteReqPb 和 BatchGetObjectRemoteReqPb 字段，新增一个字段变量表示使用什么协议。返回的会后也要带上backend

```protobuf
message GetObjectRemoteReqPb {
  string object_key = 1;
  string request_id = 2;
  bool try_lock = 3;
  uint64 version = 4;
  uint64 read_offset = 5;
  uint64 read_size = 6;
  uint64 data_size = 7;
  UrmaRemoteAddrPb urma_info = 8;
  UcpRemoteInfoPb ucp_info = 9;
  string comm_id = 10;
  string urma_instance_id = 11;
  string rh2d_backend = 12; //新增
  // put to the end, the previous data is used to generate AK and SK signatures.
  uint64 timestamp = 100;
  string signature = 101;
  string access_key = 102;
}

message BatchGetObjectRemoteReqPb {
  repeated GetObjectRemoteReqPb requests = 1;
  string comm_id = 2;
  string urma_instance_id = 3;
  string rh2d_backend = 4; //新增
  // put to the end, the previous data is used to generate AK and SK signatures.
  uint64 timestamp = 100;
  string signature = 101;
  string access_key = 102;
}

message RemoteH2DRootInfoPb {
  bytes internal = 1;
  string rh2d_backend = 2;
}

message RemoteHostSegmentPb {
  bytes name = 1;
  uint64 seg_va = 2;
  uint64 seg_len = 3;
  uint64 seg_data_offset = 4;
  string rh2d_backend = 5;
}


```

