YAP项目中的内存分配有两种，动态分配（IDynamicObject）和共享分配（ISharedObject）。两种分配方式具体特点如下：

**动态分配：**
- 数据所有者负责删除数据。
- 利用这种方式分配内存的类必须实现DeleteThis()函数。
- 为了方便使用DynamicObject，利用YapDynamic类包装，返回shared_ptr指针，能够使得数据所有者自动调用DeleteThis()。

具体使用方法如下：
```C++
auto iter = YapDynamic(inputs->GetIterator());
```
---
**共享分配：**
- 类似于SharedPtr，数据每被用到一次，计数器+1，不用后计数器-1。
- 利用这种方式分配内存的类，必须实现Lock()和Release()两个函数。
- 为了方便使用SharedObject类，引入YapShared类进行包装，获得SmartPtr指针，能够使得用到数据的类自动调用Lock()和Release()。

具体使用方法如下：
```C++
	auto real_data = YapShared(new Yap::DoubleData(data->GetDimensions())) ;
```



