GPUDirect RDMA 的典型应用场景是 NIC 网卡直接从 GPU 显存中 DMA 读取数据，并写入网卡自身的发送缓冲区中。数据搬运路径不经过 CPU 和主机内存，而是通过 PCIe 直接完成。 对于需要传输的 GPU 内存，该内存通常由用户通过 cudaMalloc 分配，起始地址为 void* buf，大小为 size。用户态将该地址传递给 NIC 的内核驱动，由内核驱动调用 nvidia_p2p_get_pages() 将对应的 GPU 页面 pin 住，并获得一组可供 PCIe 设备使用的 DMA 地址映射信息。 NIC 驱动随后根据这些 DMA 地址构建 DMA 描述符，发起 PCIe DMA 读操作，从 GPU 显存中直接读取数据到网卡的发送缓冲区中。

**IOMMU 允许“不同系统 / 不同设备，用同一个 DMA 地址，但写到不同内存”；
 而 GPUDirect RDMA 要求“不同设备，用同一个 DMA 地址，写到同一块 GPU 显存”。**

这就是为什么：

- 虚拟化离不开 IOMMU
- GPUDirect RDMA 往往要求 IOMMU passthrough 或关闭