## IProcessorManager(ProcessorManagerImp)
ProcessorManager类负责管理插件（plugin）里面的所有processor，它包含所有processor的相关信息。IProcessorManager是ProcessorManager的接口，并且从它派生出了ProcessorManagerImp。

### Methods：
* GetFirstProcessor
       获得插件(plugin)里面的第一个processor。
* GetNextProcessor
       获得当前processor的下一个processor。
* GetProcessor
       获得某个特定的processor。
* Release
       释放掉容器里面的所有processor。

## IProcessor(ProcessorImp)

IProcessor是Processor的接口，从它派生出了ProcessorImp。Processor类定义了processor，规定一个processor需要实现哪些方法。
每个processor会有若干个端口（port），用来输入和输出数据。
每个processor可能会有各种属性（property）。

### Methods：
* Clone: 复制当前processor的实例。
* Release: 释放当前processor的资源。
* Input: 向当前处理模块馈送数据。
* Link: 将指定处理模块的输入端口链接到当前模块指定的输出端口上。
* GetClassId: 获得某种processor的ID。
* GetInstanceId: 获得某种processor一个实例的ID。
* SetClassId: 设置某种processor的ID。
* SetInstanceId: 设置某种processor一个实例的ID。
* GetInputPortEnumerator:
* GetOutputPortEnumerator:
* GetProperties: 获得属性访问接口。
* LinkProperty: 将指定名称的属性与参数空间的参数相关联。
* UpdateProperties: 接口用户调用这个函数来通知模块利用参数空间中的参数更新属性。

## IPropertyEnumerator
每个processor可能会有若干property的输入，IPropertyEnumerator用来获取不同property。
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

