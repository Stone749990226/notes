`try_send_via_connector`函数的次一个参数为`connector`，调用put方法

put方法先将data进行serialize，

第一种情况：如果size大于shm_threshold_bytes则使用SharedMemory，调用`shm_write_bytes`方法

```python
def shm_write_bytes(payload: bytes) -> dict[str, Any]:
    """Write bytes into SharedMemory and return meta dict {name,size}.

    Caller should close the segment; the receiver should unlink.
    """
    shm = _shm.SharedMemory(create=True, size=len(payload))
    mv = memoryview(shm.buf)
    mv[: len(payload)] = payload
    del mv
    meta = {"name": shm.name, "size": len(payload)}
    try:
        shm.close()
    except Exception as e:
        logger.debug("Failed to close shared memory: %s", e)
    return meta
```

把payload写入共享内存，传递共享内存的name，这样可以避免重复序列化需要传递的大段信息（一些队列的实现中，把元素传入队列之前会序列化一次）。所以使用sharedmemory只需要在计算size的时候序列化一次就够了

第二种，如果size较小：直接inline传递。小对象直接序列化后通过队列、管道等 IPC 机制传递，速度极快，无需额外内存分配和清理。