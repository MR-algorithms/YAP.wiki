## IProcessorManager
（作为ProcessorManager的接口）一个流水线可能会包含若干个Processor，ProcessorManager类用来管理流水线中的Processor。包括获取某一个Processor，释放Processor等。
### Methods：
* GetFirstProcessor

       获得插件(plugin)里面的第一个processor.
* GetNextProcessor

       获得当前processor的下一个processor.
* GetProcessor

       获得某个特定的processor.
* Release

       释放掉容器里面的所有processor.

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

## IPropertyEnumerator
每个Processor可能会有若干Property的输入，IPropertyEnumerator用来获取不同Property。
### Methods：
* GetFirst
* GetNext
* GetProperty

## IProperty
* 定义Property，规定Property的名字，类型，和对该Property的描述。
* 针对Property的类型，我们又定义了四种PropertyType（枚举变量），分别是PropertyBool、PropertyInt、PropertyFloat和PropertyString。

### Methods:
* GetName
* GetType
* GetDescription

## IPortEnumerator
每个Processor会有输入和输出Port若干个，IPortEnumerator用来获取这些的Port。
### Methods:
* GetFirstPort
* GetNextPort
* GetPort

## IPort
Port是数据流入和流出Processor的通道，因此它会识别输入或输出一个Processor的数据的类型和维度，不匹配的类型和维度的数据无法进入Port。
### Methods：
* GetDataType
* GetDimensions
* GetName

