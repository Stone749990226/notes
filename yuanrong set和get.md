在`python/yr/datasystem/kv_client.py`文件中，`KVClient`类

```python
    def set(self, key, val, write_mode=WriteMode.NONE_L2_CACHE, ttl_second=0):
        args = [
            ["key", key, str],
            ["val", val, memoryview, bytes, bytearray, str],
            //...
        ]
        status = self._client.Set(key, val, write_mode.value, ttl_second)
        if status.is_error():
            raise RuntimeError(status.to_string())
            
```

注意这里的val：

> memoryview:内存视图（零拷贝）
>
> bytes- 不可变字节序列，例如b"hello"字符串字面量、bytes([65, 66, 67])
>
> bytearray：可变字节序列，例如ba = bytearray(b"hello")可以ba[0] = 72修改和ba.append(33)添加
>
> str：Unicode字符串，不可变

调用底层C++的绑定

`src/datasystem/pybind_api/pybind_register_kv.cpp`中

```c++
.def("Set",
     [](ObjectClientImpl &client, const std::string &key, const py::buffer &val, WriteMode writeMode,
        uint32_t ttlSecond) {
         TraceGuard traceGuard = Trace::Instance().SetTraceUUID();
         py::buffer_info info(val.request());
         StringView strView(reinterpret_cast<const char *>(info.ptr), info.size);
         SetParam param{ .writeMode = writeMode, .ttlSecond = ttlSecond };
         AccessRecorder accessPoint(AccessRecorderKey::DS_KV_CLIENT_SET);
         Status rc = client.Set(key, strView, param);
         RequestParam reqParam;
         reqParam.objectKey = key.substr(0, LOG_TOTAL_KEYS_SIZE_LIMIT);
         reqParam.writeMode = std::to_string(static_cast<int>(writeMode));
         reqParam.ttlSecond = std::to_string(ttlSecond);
         accessPoint.Record(rc.GetCode(), std::to_string(info.size), reqParam, rc.GetMsg());
         return rc;
     })
```

使用py::buffer作为val的接受类型，可以接受bytes、bytearray、memoryview、numpy.ndarray等，直接获取Python数据的指针，无需复制

将数据转换为`const char *`然后构造`StringView`类，含有起始地址和len

`Status rc = client.Set(key, strView, param);`为Set的核心实现

`src/datasystem/client/object_cache/object_client_impl.cpp`中

```c++
Status ObjectClientImpl::Set(const std::string &key, const StringView &val, const SetParam &setParam)
{
    RETURN_IF_NOT_OK(IsClientReady());
    RETURN_IF_NOT_OK(CheckValidObjectKey(key));
    FullParam param;
    param.writeMode = setParam.writeMode;
    param.consistencyType = ConsistencyType::CAUSAL;
    param.cacheType = setParam.cacheType;
    return Put(key, reinterpret_cast<const uint8_t *>(val.data()), val.size(), param, {}, setParam.ttlSecond,
               static_cast<int>(setParam.existence));
}
```

> 分布式系统中的一致性：
>
> PRAM一致性（Pipelined RAM一致性）：同一个进程写操作的顺序在其他进程的视角来看不能混乱，但是不同进程之间写操作的顺序可以不一致
> 例如进程A：WA1->WA2，进程B：WB1->WB2，那么进程C看到的写操作的顺序可以是WA1->WB1->WA2->WB2或者WA1->WA2->WB1->WB2
>
> Causal一致性：
>
> 如果A操作导致B，那么所有进程必须看到A在B之前，比如A写了x而B读了x，必须保证其他进程也看到这个顺序。因此Causal一致性要求更高

```c++
Status ObjectClientImpl::Put(const std::string &objectKey, const uint8_t *data, uint64_t size, const FullParam &param,
                             const std::unordered_set<std::string> &nestedObjectKeys, uint32_t ttlSecond, int existence)
{
    std::shared_ptr<ClientWorkerApi> workerApi;
    std::unique_ptr<Raii> raii;
    RETURN_IF_NOT_OK(GetAvailableWorkerApi(workerApi, raii));

    LOG(INFO) << "Begin to put and seal object, object_key: " << objectKey;
    bool isShm = workerApi->ShmCreateable(size);
    if (isShm) {
        RETURN_IF_NOT_OK(
            ProcessShmPut(objectKey, data, size, param, nestedObjectKeys, ttlSecond, workerApi, existence));
    } else {
        // Construct info to put.
        auto objInfo = MakeObjectBufferInfo(objectKey, const_cast<uint8_t *>(data), size, 0, param, false, 0);
        RETURN_IF_NOT_OK_PRINT_ERROR_MSG(
            workerApi->Publish(objInfo, isShm, false, nestedObjectKeys, ttlSecond, existence),
            FormatString("Put object %s", objectKey));
    }
    LOG(INFO) << "Finished putting and sealing object, object_key: " << objectKey;
    return Status::OK();
}
```

判断是否使用共享内存，如果使用的话，进入`ProcessShmPut`函数，否则进入`MakeObjectBufferInfo`函数

ProcessShmPut的参数一个是key，一个是value的起始地址和大小

```c++
Status ObjectClientImpl::ProcessShmPut(const std::string &objectKey, const uint8_t *data, uint64_t size,
                                       const FullParam &param, const std::unordered_set<std::string> &nestedObjectKeys,
                                       uint32_t ttlSecond, const std::shared_ptr<ClientWorkerApi> &workerApi,
                                       int existence)
{
    // Create a buffer first.
    auto shmBuf = std::make_shared<ShmUnitInfo>();
    uint32_t version = 0;
    uint64_t metadataSize = 0;
    RETURN_IF_NOT_OK(workerApi->Create(objectKey, size, version, metadataSize, shmBuf, param.cacheType));
    RETURN_IF_NOT_OK(mmapManager_->LookupUnitsAndMmapFd("", shmBuf));
    auto mmapEntry = mmapManager_->GetMmapEntryByFd(shmBuf->fd);
    CHECK_FAIL_RETURN_STATUS(mmapEntry != nullptr, StatusCode::K_RUNTIME_ERROR, "Get mmap entry failed");
    auto objInfo = MakeObjectBufferInfo(objectKey, (uint8_t *)(shmBuf->pointer) + shmBuf->offset, size, metadataSize,
                                        param, false, version, shmBuf->id, nullptr, std::move(mmapEntry));
    std::shared_ptr<Buffer> buffer;
    std::shared_lock<std::shared_timed_mutex> lck(memoryRefMutex_);
    // Acquire accessor to protect later publish.
    TbbMemoryRefTable::accessor accessor;
    CHECK_FAIL_RETURN_STATUS(memoryRefCount_.emplace(accessor, shmBuf->id, 1), StatusCode::K_RUNTIME_ERROR,
                             FormatString("shmId not uuid, shmId is %s", shmBuf->id));

    RETURN_IF_NOT_OK(Buffer::CreateBuffer(objInfo, shared_from_this(), buffer));

    // Copy user data into the shared memory buffer.
    // no need call WLatch, the other thread cannot change before publish
    RETURN_IF_NOT_OK(buffer->MemoryCopy(data, size));

    // Start to send put request.
    // In this case buffer is local data, but rpc must be locked.:
    RETURN_IF_NOT_OK_PRINT_ERROR_MSG(workerApi->Publish(objInfo, true, false, nestedObjectKeys, ttlSecond, existence),
                                     FormatString("Put object %s", objectKey));
    buffer->SetVisibility(true);
    // Destruct Buffer With Lock.
    auto status = DecreaseRefCntByAccessor(accessor, true);
    if (status.IsError()) {
        RETURN_IF_NOT_OK_PRINT_ERROR_MSG(status, "Failed to handler memory release.");
    }
    buffer->isReleased_ = true;
    accessor.release();  // avoid deadlock in buffer destroy.
    return Status::OK();
}
```

首先需要`workerApi->Create(objectKey, size, version, metadataSize, shmBuf, param.cacheType)`创建共享内存单元