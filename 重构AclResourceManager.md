## 文件改动

### 新增文件

#### common的device目录下：

`src/datasystem/common/device/resource_mgr.h`

`src/datasystem/common/device/resource_mgr.cpp`

#### ascend专属目录下：

`src/datasystem/common/device/ascend/acl_device_resource.h`

`src/datasystem/common/device/ascend/acl_device_resource.cpp`

`src/datasystem/common/device/ascend/acl_memcpy_pool.h`

`src/datasystem/common/device/ascend/acl_memcpy_pool.cpp`

### 删除文件

`src/datasystem/common/device/ascend/acl_resource_manager.cpp`

## 核心拆分思想

原设计：AclResourceManager类的本质是Host/Device内存+线程池资源管理器+Device Stream管理器，有一个内部类DeviceResource与ACL强耦合，为了支持Cuda必须将这个内部类独立出来



![image-20260211173529256](assets/image-20260211173529256.png)

AclResourceManager提供的下面四个方法也和Acl强相关，也必须解耦合

![image-20260211173859305](assets/image-20260211173859305.png)



因此首先将内部类DeviceResource独立出来，放在`src/datasystem/common/device/ascend/acl_device_resource.h`这个目录下

![image-20260211174012544](assets/image-20260211174012544.png)

采用using+ifdef的形式引入

![image-20260211174129081](assets/image-20260211174129081.png)

这里统一使用using的结果

![image-20260211174655413](assets/image-20260211174655413.png)

## 设计1

src/datasystem/common/device/ascend/acl_resource_manager.cpp

![image-20260211111500961](assets/image-20260211111500961.png)

用make_unique定义shared_ptr不太常规

![image-20260211111815448](assets/image-20260211111815448.png)

它的使用方式都是  `std::shared_ptr<AclHostMemMgr> &Host()`，所有权始终在 `AclResourceManager` 一个地方，既然没有共享所有权的场景，用 `std::unique_ptr` 就够了，语义也更准确——明确表达"这个对象由 `AclResourceManager` 独占"。`shared_ptr` 在这里引入了不必要的引用计数开销，还会让读代码的人误以为存在共享所有权。

![image-20260211111908428](assets/image-20260211111908428.png)

![image-20260211111944328](assets/image-20260211111944328.png)

因此修改为

```c++
    std::unique_ptr<HostMemMgr> hostMemMgr_;
    std::unique_ptr<DeviceMemMgr> deviceMemMgr_;
```

![image-20260211112405680](assets/image-20260211112405680.png)



下面分析一下` std::shared_lock<std::shared_timed_mutex> rlocker(mutex_);`是否是多余的？

对于调用方，明显拿到引用后，锁就已经释放了，保护形同虚设。AclResourceManager采用懒初始化策略，真正用到的时候才会初始化，否则一开始只是被挂在ClientDeviceObjectManager类下的私有成员`AclResourceManager aclResourceMgr_;`，其默认构造函数只有

```c++
AclResourceManager::AclResourceManager()
{
    deviceResources_.reserve(MAX_DEVICE_COUNT);
    for (size_t deviceId = 0; deviceId < MAX_DEVICE_COUNT; deviceId++) {
        deviceResources_.emplace_back(std::make_unique<DeviceResource>(deviceId));
    }
    config.Init();
}
```

真正初始化是这里Init的时候，

![image-20260211114725521](assets/image-20260211114725521.png)

与HostMemMgr和DeviceMemMgr的Init相关就在AclMemcpyBachH2D中，需要初始化

![image-20260211115211804](assets/image-20260211115211804.png)

而FftsPipelineCopierBase对这个Host和Device MemMgr的使用都在Init之后，所以感觉这个锁是可以去掉的

## 设计2

这里有大段重复代码

![image-20260211150538904](assets/image-20260211150538904.png)

这些重复的代码都是从deviceResources数组里取deviceId那一个

逐一检查后发现，这些函数都是为了给FftsPipelineCopierBase相关类使用的

![image-20260211150623826](assets/image-20260211150623826.png)

而一个这个FftsPipelineCopierBase实例就拿一个`deviceId_`

![image-20260211150715291](assets/image-20260211150715291.png)

既然如此不如直接设计为其持有这个deviceResources数组中的一个元素

![image-20260211150854999](assets/image-20260211150854999.png)

这样调用时自动越界检查而且只需要定义一次

![image-20260211154315857](assets/image-20260211154315857.png)

并且FftsPipelineD2HCopier本质上是一个拷贝的辅助类，其deviceResource的生命周期肯定比resourceMgr要短，所以可以设计为引用类型

## 设计3

ResourceMgr本质上是管理一系列的内存、线程池资源，所以我认为`swapOutPool_`和`swapInPool_`的线程资源也应该放在这里面

![image-20260211161412130](assets/image-20260211161412130.png)

之前是放在`ClientDeviceObjectManager`中

![image-20260211161533248](assets/image-20260211161533248.png)

## 设计4

感觉下面的拷贝策略写得比较乱，又是区分D2H和H2D的又是有个总的函数MemcpyBatch，而且在ClientDeviceObjectManager里与ACL专属的FFTS耦合性非常强。

![image-20260211162430601](assets/image-20260211162430601.png)

![image-20260211164421238](assets/image-20260211164421238.png)

重新设计：

![image-20260211170957507](assets/image-20260211170957507.png)

config.policyH2D等策略本来就是ResourceMgr的成员，就不用像之前一样再get出来比较一遍了

![image-20260211171016314](assets/image-20260211171016314.png)

![image-20260211171128777](assets/image-20260211171128777.png)

通过ifdef的形式，将AsyncMemCopyPool的具体实现隐藏到AsyncAclMemCopyPool中，其关于FFTS策略的比较也完全解耦到`src/datasystem/common/device/ascend`这个目录而不是之前的`ClientDeviceObjectManager`类里

![image-20260211171253422](assets/image-20260211171253422.png)



## 设计的缺陷

目前必须要用前置声明来防止循环引用头文件，由于使用了ifdef`src/datasystem/common/device/ascend/acl_device_resource.h`和外层的`src/datasystem/common/device/resource_mgr.h`有相互包含的关系，使用前置声明可以编译通过但是流水线会报警告



另外由于在设计2中把FftsPipelineCopierBase的deviceResource独立出来了，原来是持有整个ResourceManager的，所以原方案要求ResourceManager不仅提供内存分配功能，还要提供下面这些ACL特定的函数

![image-20260212095642904](assets/image-20260212095642904.png)

现在将deviceResource独立出来，可以不用在外层设计中提供这些接口，但是内存接口要继续提供，所以这里的构造函数会很长

![image-20260212095339375](assets/image-20260212095339375.png)

另外流水线上目前一些代码会报*函数体代码行数（非空非注释）不超过50行；*的错误，但是原版代码就是很大