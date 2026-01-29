官方文档：[GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/)

GPU Direct Storage技术（GDS）提供了GPU memory和存储设备直接进行数据传输的通路，传统的数据传输需要由CPU在内存中构建一个buffer缓冲区

GPU直接数据传输到存储设备上，需要CPU先准备通信，因为第三方设备不会直接把自己的内存暴露给其他DMA引擎直接寻址

GDS 功能通过 `.cuFile` API 公开， `libcufile.so` 用于动态链接， `libcufile_static.a` 提供 cuFile API。用于静态链接。

要使用DMA传输必须将GPU上的显存绑定到特定的内存地址，也就是需要使用cudaMalloc分配内存而并非cudaMallocManaged 或 malloc

> cudaMalloc是直接在GPU设备上分配一块显存的函数，CPU不能直接访问，而是要先通过cudaMemcpy拷贝到内存上，CPU只能直接访问内存
>
> cudaMallocManaged是分配一块地址空间，这块空间CPU和GPU都能访问，背后底层原理是CUDA运行时系统会自动处理内存的迁移，开发者不需要通过cudaMemcpy手动拷贝数据
>
> malloc是在CPU的主机内存上分配一段内存，可以被操作系统任意分页和移动，比如内存不够了先被换出到磁盘上，物理地址不固定，并且这一大块内存可能在一些不连续的页上，应用程序只能看到虚拟的内存地址，GPU无法直接对其进行DMA操作
>
> cudaMallocHost：在CPU的主机上分配固定的内存，DMA可以直接访问，不会被换出
>
> DMA需要一个稳定的物理地址，所以只能是cudaMalloc分配的显存

## 核心API介绍

### cuFileDriverOpen

显式初始化驱动程序

```c++
status = cuFileDriverOpen();
if (status.err != CU_FILE_SUCCESS) {
    return EXIT_FAILURE;
}
```

这个操作是可选的，如果没有调用，驱动程序初始化会在首次使用时隐式进行

### cuFileHandleRegister 

将操作系统文件描述符fd转换为CUfileHandle_t，会评估文件读写权限和文件系统是否支持GDS。

这个`CUfileHandle_t`是操作系统无关的结构，对不同操作系统的文件描述符做了统一抽象封装

涉及到的数据结构：

```c++
typedef void* CUfileHandle_t;
/* File Handle */
enum CUfileFileHandleType {
	CU_FILE_HANDLE_TYPE_OPAQUE_FD = 1,   /*!< Linux based fd */
	CU_FILE_HANDLE_TYPE_OPAQUE_WIN32 = 2, /*!< Windows based handle (unsupported) */
    CU_FILE_HANDLE_TYPE_USERSPACE_FS = 3,  /* Userspace based FS */
};

typedef struct CUfileDescr_t {
	enum CUfileFileHandleType type; /* type of file being registered */
	union {
		int fd; 		/* Linux   */
		void *handle; 		/* Windows */
	} handle;
        const CUfileFSOps_t *fs_ops;     /* file system operation table */
}CUfileDescr_t;
```

使用方法

```c++
CUfileDescr_t cf_descr;
CUfileHandle_t cf_handle = nullptr;
std::memset(static_cast<void*>(&cf_descr), 0, sizeof(CUfileDescr_t));
fd = open(testFile.c_str(), O_CREAT | O_WRONLY | O_DIRECT | O_TRUNC, 0664);
cf_descr.handle.fd = fd;
cf_descr.type = CU_FILE_HANDLE_TYPE_OPAQUE_FD;
status = cuFileHandleRegister(&cf_handle, &cf_descr);
```

### cuFileBufRegister

把一段已存在的 GPU 或 Host 内存，注册为一个长期复用的 GPUDirect Storage I/O 缓冲区，以便存储设备能直接 DMA 访问它，并把所有昂贵的 pin / 映射 / 校验工作从 I/O 热路径中移除。

bufPtr_base可以是`cudaMalloc`的也可以是`malloc`、`mmap`的，后者没有被pin住所以要用这个来pin一下

```c++
CUfileError_t cuFileBufRegister(const void *bufPtr_base, size_t length, int flags);

void *devPtr = nullptr;
cudaMalloc(&devPtr, SIZE);
cudaMemset(static_cast<void*>(devPtr), 0xab, SIZE);
cudaStreamSynchronize(0);
status = cuFileBufRegister(devPtr, SIZE, 0);
```

如果不做这一步，后续read和write会使用内部注册的缓冲区

对于较小的 I/O 操作，不使用 cuFileBufRegister 可能会导致性能不佳。

### cuFileWrite

```c++
ssize_t cuFileWrite(CUfileHandle_t fh, const void *bufPtr_base, size_t size, off_t file_offset, off_t bufPtr_offset);
```

fh是位于主机文件系统上的文件（可能支持GDS这时会走DMA，也可能不支持这时可以配置成兼容普通路径，退化了），这个API既支持cudaMalloc的GPU显存写到文件中，也支持Host pinned memory走DMA的拷贝（这其实是传统的Direct IO，不涉及GPU，但是cuFile统一了接口）

如果bufPtr没有被cuFileBufRegister，会先拷贝到pinned buffer里再通过DMA到存储设备上，会导致性能下降

GPU显存映射到PCIe空间的窗口大小有限，但是GPU buffer可能很大，不可能一次性全部映射到BAR1，此时该API会分块使用滑动窗口和预分配的缓冲区。如果地址没有对齐也会使用预分配的缓冲区，如果你做的是非对齐 I/O，那 cuFileWrite 会用缓冲区帮你兜底，但你别指望是 GPUDirect 快路径

GDS快速路径的前提条件：

`file_offset`：4K 对齐

`size`：4K 或更大整倍数

`bufPtr_offset`：cacheline / page 对齐

提前 `cuFileBufRegister`

### cuFileRead

```c++
ssize_t cuFileRead(CUfileHandle_t fh, void *bufPtr_base, size_t size, off_t file_offset, off_t bufPtr_offset);
```

与write相反，把fh上的东西写到GPU或者Host memory

### cuFileBufDeregister 

释放缓冲区特定的 cuFile 状态

```c++
status = cuFileBufDeregister(devPtr);
```

### cuFileHandleDeregister

释放特定于文件的 cuFile 状态。

```c++
cuFileHandleDeregister(cf_handle);
```



### cuFileDriverClose 

显示释放驱动程序资源

```c++
status = cuFileDriverClose();
if (status.err != CU_FILE_SUCCESS) {
    std::cerr << "cufile driver close failed:"
        << cuFileGetErrorString(status) << std::endl;
    ret = EXIT_FAILURE;
}
```



GDS的示例在下面这个仓库中

[NVIDIA/MagnumIO: Magnum IO community repo](https://github.com/NVIDIA/MagnumIO)

## GPU显存 to 主机存储

```c++
/*
 * Copyright 2020-2025 NVIDIA Corporation.  All rights reserved.
 *
 * Please refer to the NVIDIA end user license agreement (EULA) associated
 * with this source code for terms and conditions that govern your use of
 * this software. Any use, reproduction, disclosure, or distribution of
 * this software and related documentation outside the terms of the EULA
 * is strictly prohibited.
 *
 */

/*
 * Sample cuFileWrite Test.
 * This sample program writes data from GPU memory to a file.
 * For verification, input data has a pattern.
 * User can verify the output file's data after write using:
 * hexdump -C <testFile>
 * 0000000 abab abab abab abab abab abab abab abab  |................|
 *
 * ./bufregister_write <testFile> <gpuid>
 *
 * | Output |
 * cuFileWrite with device memory registration
 * Open file: <testFile> for writing
 * Allocate device memory of size: 131072 on GPU ID: <gpuid>
 * Register device memory of size: 131072
 * Write from device memory
 * Written bytes: 131072
 * Deregister device memory
 */

#include <iostream>
#include <string>
#include <cstdlib>
#include <cstring>
#include <fcntl.h>
#include <unistd.h>

// Include CUDA runtime header file
#include <cuda_runtime.h>
// Include cuFile header file
#include <cufile.h>

#include "../include/cufile_sample_utils.hpp"

static constexpr size_t SIZE = KiB(128);

int main(int argc, char *argv[]) {
	int fd = -1;
	ssize_t ret = EXIT_SUCCESS;
	std::string testFile;
	void *devPtr = nullptr;
	int gpuid = -1;

	// cuFile Specific Variables
	CUfileError_t status;
	CUfileDescr_t cf_descr;
	CUfileHandle_t cf_handle = nullptr;

	if (argc < 3) {
		std::cerr << "Usage: " << argv[0] << " <testFile> <gpuid>" << std::endl;
		return EXIT_FAILURE;
	}

	testFile = std::string(argv[1]);
	gpuid = parseInt(argv[2]);
	check_cudaruntimecall(cudaSetDevice(gpuid));

	std::cout << "cuFileWrite with device memory registration" << std::endl;

	// Open the cuFile driver
	status = cuFileDriverOpen();
	if (status.err != CU_FILE_SUCCESS) {
		return EXIT_FAILURE;
	}

	// Opens a file to write
	std::cout << "Open file: " << testFile << " for writing" << std::endl;
	fd = open(testFile.c_str(), O_CREAT | O_WRONLY | O_DIRECT | O_TRUNC, 0664);
	if (fd < 0) {
		std::cerr << "File open error: " << cuFileGetErrorString(errno) << std::endl;
		ret = EXIT_FAILURE;
		goto close_driver;
	}

	// Initialize the cuFile descriptor
	std::memset(static_cast<void*>(&cf_descr), 0, sizeof(CUfileDescr_t));
	cf_descr.handle.fd = fd;
	cf_descr.type = CU_FILE_HANDLE_TYPE_OPAQUE_FD;
	status = cuFileHandleRegister(&cf_handle, &cf_descr);
	if (status.err != CU_FILE_SUCCESS) {
		std::cerr << "File register error: " << cuFileGetErrorString(status) << std::endl;
		ret = EXIT_FAILURE;
		goto close_file;
	}
	
	// Allocate device memory and fill with 0xab
	std::cout << "Allocate device memory of size: " 
		<< SIZE << " on GPU ID: " << gpuid << std::endl;
	check_cudaruntimecall(cudaMalloc(&devPtr, SIZE));
	check_cudaruntimecall(cudaMemset(static_cast<void*>(devPtr), 0xab, SIZE));
	check_cudaruntimecall(cudaStreamSynchronize(0));

	// Registers device memory
	std::cout << "Register device memory of size: " << SIZE << std::endl;
	status = cuFileBufRegister(devPtr, SIZE, 0);
	if (status.err != CU_FILE_SUCCESS) {
		std::cerr << "Buffer register failed: "
			<< cuFileGetErrorString(status) << std::endl;
		ret = EXIT_FAILURE;
		goto deregister_filehandle;
	}

	// Writes device memory contents to a file
	std::cout << "Write from device memory" << std::endl;
	ret = cuFileWrite(cf_handle, devPtr, SIZE, 0, 0);
	if (ret < 0) {
		if (IS_CUFILE_ERR(ret))
			std::cerr << "Write failed: " << cuFileGetErrorString(ret) << std::endl;
		else
			std::cerr << "Write failed: " << cuFileGetErrorString(errno) << std::endl;
		ret = EXIT_FAILURE;
	} else {
		std::cout << "Written bytes: " << ret << std::endl;
		ret = EXIT_SUCCESS;
	}

	// Deregister the device memory
	std::cout << "Deregister device memory" << std::endl;
	status = cuFileBufDeregister(devPtr);
	if (status.err != CU_FILE_SUCCESS) {
		std::cerr << "Buffer deregister failed: "
			<< cuFileGetErrorString(status) << std::endl;
		ret = EXIT_FAILURE;
	}

// Cleanup labels
deregister_filehandle:
	if (cf_handle) cuFileHandleDeregister(cf_handle);
close_file:
	if (fd >= 0) close(fd);
close_driver:
	status = cuFileDriverClose();
	if (status.err != CU_FILE_SUCCESS) {
		std::cerr << "cufile driver close failed:"
			<< cuFileGetErrorString(status) << std::endl;
		ret = EXIT_FAILURE;
	}

	// Free the device memory
	if (devPtr) check_cudaruntimecall(cudaFree(devPtr));

	return ret;
}

```

