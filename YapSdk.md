## IProcessorManager(CProcessorManagerImp)
ProcessorManager类负责管理插件（plugin）里面的所有processor，它包含所有processor的相关信息。IProcessorManager是ProcessorManager的接口，并且从它派生出了CProcessorManagerImp。

### Methods：
* GetFirstProcessor：
  获得插件(plugin)里面的第一个processor。
* GetNextProcessor：
  获得当前processor的下一个processor。
* GetProcessor：
  获得某个特定的processor。
* Release：
  释放掉容器里面的所有processor。

## IProcessor(CProcessorImp)

IProcessor是Processor类的接口，从它派生出了CProcessorImp。Processor类定义了processor，规定一个processor需要实现哪些方法。
每个processor会有若干个端口（port），用来输入和输出数据。
每个processor可能会有各种属性（property）。

### Methods：
* Clone：
  复制当前processor的实例。
* Release：
  释放当前processor的资源。
* Input：
  向当前处理模块馈送数据。
* Link： 
  将指定处理模块的输入端口链接到当前模块指定的输出端口上。
* GetClassId： 
  获得某种processor的ID。
* GetInstanceId： 
  获得某种processor一个实例的ID。
* SetClassId：
  设置某种processor的ID。
* SetInstanceId： 
  设置某种processor一个实例的ID。
* GetInputPortEnumerator:
* GetOutputPortEnumerator:
* GetProperties： 
  获得属性访问接口。
* LinkProperty： 
  将指定名称的属性与参数空间的参数相关联。
* UpdateProperties： 
  接口用户调用这个函数来通知模块利用参数空间中的参数更新属性。

## IPropertyEnumerator(CPropertyEnumeratorImp)
IPropertyEnumerator是PropertyEnumerator类的接口，从它派生出CPropertyEnumeratorImp。每个processor可能会有若干property，PropertyEnumerator类用来保存所有的property。
### Methods：
* GetFirst：
  获得属性容器里面的第一个属性。
* GetNext：
  获得容器里当前属性的下一个属性。
* GetProperty：
  获得容器里某个特定的属性。

## IProperty(CProperty)
* IProperty是Property类的接口，从它派生出CProperty。Property类定义了property，规定property的名字，类型，和对该property的描述。
* 针对property的类型，我们又定义了四种PropertyType（枚举变量），分别是PropertyBool、PropertyInt、PropertyFloat和PropertyString。

### Methods:
* GetName：
  获得某个属性的名字。
* GetType：
  获得属性的类型。
* GetDescription：
  获得对于某个属性的具体描述。

## IPortEnumerator(CPortEnumerator)
IPortEnumerator是PortEnumerator类的接口，从它派生出CPortEnumerator。每个processor会有输入和输出端口(port)若干个，PortEnumerator用来保存这些的port。

### Methods:
* GetFirstPort：
  获得容器里的第一个端口(port)。
* GetNextPort：
  获得容器里当前端口的下一个端口。
* GetPort：
  获得容器里某个特定的端口。

## IPort(CPort)
IPort是Port类的接口，从它派生出了CPort。Port类是数据流入和流出rocessor的端口，因此它会识别输入或输出一个processor的数据的类型和维度，不匹配的类型和维度的数据无法进入port。

### Methods：
* GetDataType：
  获得端口(port)可接受数据的类型。
* GetDimensions：
  获得端口(port)可接受数据的维度。
* GetName：
  获得某个端口的名字。

## IData(CDataImp)
IData是Data类的接口，从它派生出了CDataImp。Data类负责管理数据。

### Methods:
* GetData:
获得数据。
* GetDataType:
获得数据的类型。
* GetDimensions: 
获得数据的维度信息。

## IDimensions(CDimensionsImp)
