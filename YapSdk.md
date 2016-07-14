## IProcessorManager
一个流水线可能会包含若干个Processor，ProcessorManager类用来管理流水线中的Processor。包括获取某一个Processor，释放Processor等。
### Methods：
* GetFirstProcessor
* GetNextProcessor
* GetProcessor
* Release

## IProcessor
定义Processor，规定一个Processor需要实现哪些方法。
每个Processor会有若干个Port，用来输入和输出数据。
每个Processor可能会有Property的设置。
### Methods：
* Clone: 复制当前Processor的实例。
* Release: 释放当前Processor的资源。
* Input: 向当前处理模块馈送数据。
* Link: 将指定处理模块的输入端口链接到当前模块指定的输出端口上。
* GetClassId: 获得某种Processor的ID。
* GetInstanceId: 获得某种Processor一个实例的ID。
* SetClassId: 设置某种Processor的ID。
* SetInstanceId: 设置某种Processor一个实例的ID。
* GetInputPortEnumerator:
* GetOutputPortEnumerator:
* GetProperties: 获得属性访问接口。
* LinkProperty: 将指定名称的属性与参数空间的参数相关联。
* UpdateProperties: 接口用户调用这个函数来通知模块利用参数空间中的参数更新属性。