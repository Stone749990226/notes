## Mooncake Store

其key是通过value的哈希运算出来的，因此插入后值不可变，和Redis不一样

<img src="https://kvcache-ai.github.io/Mooncake/_images/mooncake-store-preview.png"> 

`Master Service`：负责协调整个集群的逻辑存储空间池，管理节点的加入和离开事件。它负责对象空间分配和元数据维护。其内存分配和驱逐策略经过专门设计和优化，以满足 LLM 推理工作负载的需求。作为独立进程运行，并向外部组件公开 RPC 服务。请注意， `Transfer Engine` 所需的 `metadata service` （通过 etcd、Redis 或 HTTP 等）未包含在 `Master Service` 中，需要单独部署。

`Client`：有传统client一样的put和get功能，例如把kv cache存进去，取出来。同时也作为Store Server。**每一个 Client 进程本身**都会 **在本地分配一段连续内存**，这段内存是 **整个分布式 KVCache 的一部分**。这段内存不只给自己用还可以被其他 Client 通过 RDMA / TE 直接访问。数据拷贝路径Client A  ──RDMA / TE──▶  Client B，完全不经过Master

Mooncake Client有两块内存（放在DRAM里）：

- Global Segment：作为分布式 KVCache 的一部分，被其他 Client 访问，是连续内存，注册到 TE / RDMA，可被远程 RDMA Read / Write
- Local Buffer：Client 自己发起 Get / Put 时使用的临时缓冲

Client的两种模式：

1. **Embedded mode**:通过作为共享库导入，在与 LLM 推理程序（例如，vLLM 实例）相同的进程中运行。
2. **Standalone mode**：Client 分为两部分： 虚拟 Client 和真实 Client 。dummy Client 只是“长在应用进程里的手柄”，real Client 才是真正的 RDMA + 内存 + Store 节点



Mooncake的Put调用逻辑

`mooncake-integration/store/store_py.cpp`代码中使用pybind11绑定了put方法

```c++
        .def(
            "put",
            [](MooncakeStorePyWrapper &self, const std::string &key,
               py::buffer buf,
               const ReplicateConfig &config = ReplicateConfig{}) {
                py::buffer_info info = buf.request(/*writable=*/false);
                py::gil_scoped_release release;
                return self.store_->put(
                    key,
                    std::span<const char>(static_cast<char *>(info.ptr),
                                          static_cast<size_t>(info.size)),
                    config);
            },
            py::arg("key"), py::arg("value"),
            py::arg("config") = ReplicateConfig{})
```

这里的`self.store_`是一个`PyClient`类，即Python-specific wrapper class for client interface

`RealClient`和`DummyClient`都继承自这个类。关键是调用`self.store_->put`

### RealClient的put

```c++
int RealClient::put(const std::string &key, std::span<const char> value,
                    const ReplicateConfig &config) {
    return to_py_ret(
        put_internal(key, value, config, client_buffer_allocator_));
}
```

```c++
tl::expected<void, ErrorCode> RealClient::put_internal(
    const std::string &key, std::span<const char> value,
    const ReplicateConfig &config,
    std::shared_ptr<ClientBufferAllocator> client_buffer_allocator) {
    if (config.prefer_alloc_in_same_node) {
        LOG(ERROR) << "prefer_alloc_in_same_node is not supported.";
        return tl::unexpected(ErrorCode::INVALID_PARAMS);
    }
    if (!client_) {
        LOG(ERROR) << "Client is not initialized";
        return tl::unexpected(ErrorCode::INVALID_PARAMS);
    }
    if (!client_buffer_allocator) {
        LOG(ERROR) << "Client buffer allocator is not provided";
        return tl::unexpected(ErrorCode::INVALID_PARAMS);
    }
    // 核心在于分配一段内存
    auto alloc_result = client_buffer_allocator->allocate(value.size_bytes());
    if (!alloc_result) {
        LOG(ERROR) << "Failed to allocate buffer for put operation, key: "
                   << key << ", value size: " << value.size();
        return tl::unexpected(ErrorCode::INVALID_PARAMS);
    }
    auto &buffer_handle = *alloc_result;
    memcpy(buffer_handle.ptr(), value.data(), value.size_bytes());

    std::vector<Slice> slices = split_into_slices(buffer_handle);
	// 这里再调用put方法
    auto put_result = client_->Put(key, slices, config);
    if (!put_result) {
        return tl::unexpected(put_result.error());
    }

    return {};
}
```

内存分配器的创建代码如下，从`local_buffer_size`中取出内存，所以应该一次put的值不能超过`local_buffer_size`

```c++
    client_buffer_allocator_ = ClientBufferAllocator::create(
        local_buffer_size, this->protocol, should_use_hugepage);
    if (local_buffer_size > 0) {
        LOG(INFO) << "Registering local memory: " << local_buffer_size
                  << " bytes";
        auto result = client_->RegisterLocalMemory(
            client_buffer_allocator_->getBase(), local_buffer_size,
            kWildcardLocation, false, true);
        if (!result.has_value()) {
            LOG(ERROR) << "Failed to register local memory: "
                       << toString(result.error());
            return tl::unexpected(result.error());
        }
    } else {
        LOG(INFO) << "Local buffer size is 0, skip registering local memory";
    }
```

`client_->Put(key, slices, config)`的实现

```c++
tl::expected<void, ErrorCode> Client::Put(const ObjectKey& key,
                                          std::vector<Slice>& slices,
                                          const ReplicateConfig& config) {
    // Prepare slice lengths
    std::vector<size_t> slice_lengths;
    for (size_t i = 0; i < slices.size(); ++i) {
        slice_lengths.emplace_back(slices[i].size);
    }

    // Start put operation
    auto start_result = master_client_.PutStart(key, slice_lengths, config);
    if (!start_result) {
        ErrorCode err = start_result.error();
        if (err == ErrorCode::OBJECT_ALREADY_EXISTS) {
            VLOG(1) << "object_already_exists key=" << key;
            return {};
        }
        if (err == ErrorCode::NO_AVAILABLE_HANDLE) {
            LOG(WARNING) << "Failed to start put operation for key=" << key
                         << PUT_NO_SPACE_HELPER_STR;
        } else {
            LOG(ERROR) << "Failed to start put operation for key=" << key
                       << ": " << toString(err);
        }
        return tl::unexpected(err);
    }

    // Record Put transfer latency (all replicas)
    auto t0_put = std::chrono::steady_clock::now();

    // We must deal with disk replica first, then the disk putrevoke/putend can
    // be called surely
    if (storage_backend_) {
        for (auto it = start_result.value().rbegin();
             it != start_result.value().rend(); ++it) {
            const auto& replica = *it;
            if (replica.is_disk_replica()) {
                // Store to local file if storage backend is available
                auto disk_descriptor = replica.get_disk_descriptor();
                PutToLocalFile(key, slices, disk_descriptor);
                break;  // Only one disk replica is needed
            }
        }
    }

    for (const auto& replica : start_result.value()) {
        if (replica.is_memory_replica()) {
            // Transfer data using allocated handles from all replicas
            ErrorCode transfer_err = TransferWrite(replica, slices);
            if (transfer_err != ErrorCode::OK) {
                // Revoke put operation
                auto revoke_result =
                    master_client_.PutRevoke(key, ReplicaType::MEMORY);
                if (!revoke_result) {
                    LOG(ERROR) << "Failed to revoke put operation";
                    return tl::unexpected(revoke_result.error());
                }
                return tl::unexpected(transfer_err);
            }
        }
    }

    auto us_put = std::chrono::duration_cast<std::chrono::microseconds>(
                      std::chrono::steady_clock::now() - t0_put)
                      .count();
    if (metrics_) {
        metrics_->transfer_metric.put_latency_us.observe(us_put);
    }

    // End put operation
    auto end_result = master_client_.PutEnd(key, ReplicaType::MEMORY);
    if (!end_result) {
        ErrorCode err = end_result.error();
        LOG(ERROR) << "Failed to end put operation: " << err;
        return tl::unexpected(err);
    }

    return {};
}

```

- 调用 master_client_.PutStart，传入 key、分片长度和副本配置 config，向元数据服务器申请写入权限和分配副本。
- 如果启用了 storage_backend_（即支持持久化），优先遍历所有副本，找到磁盘副本，调用 PutToLocalFile 将数据写入本地磁盘，只处理一个磁盘副本。
- 遍历所有副本，找到内存副本，调用 TransferWrite 将数据分片写入分布式内存。
- 如果写入失败，调用 master_client_.PutRevoke 撤销写入操作，并返回错误