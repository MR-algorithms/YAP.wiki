## Processor开发者篇
### [什么是Processor？](WhatsProcessor)
### 如何编写processor？
    
为了实现自己的Processor类，首先从ProcessorImpl派生自己的Processor类，然后编写类的构造函数，改写纯虚函数Clone()、Input()。具体步骤如下：

**1. 从类ProcessorImpl派生自己的Processor类：**

```
class ComplexSplitter :public ProcessorImpl
{
public:
	ComplexSplitter();;
	~ComplexSplitter();

protected:
	virtual IProcessor * Clone() override;
	virtual bool Input(const wchar_t * port, IData * data) override;
    ...
};
```

**2. 编写类的构造函数**

在构造函数中调用基类的构造函数，并将Processor类的标识字符串（类名）传递给基类；调用AddInput(), AddOutput()函数，为Processor添加输入及输出端口；调用AddProperty()为处理器添加属性等。
```
ComplexSplitter::ComplexSplitter() :
	ProcessorImpl(L"ComplexSplitter")
{
	AddInput(L"Input", YAP_ANY_DIMENSION, DataTypeComplexDouble);
	AddOutput(L"Real", YAP_ANY_DIMENSION, DataTypeDouble);
	AddOutput(L"Imaginary", YAP_ANY_DIMENSION, DataTypeDouble);
}
```

**3. 编写Clone()函数**

返回克隆的Processor对象，建议按如下方式实现：

```
Yap::IProcessor * Yap::ComplexSplitter::Clone()
{
	return new(nothrow) ComplexSplitter(*this);
}
```

**4. 编写Input()函数**

Input()函数中，处理器根据当前数据输入的端口，决定是否进行计算，并根据情况将计算的结果馈送如特定的输出端口。函数中可根据需要，对于输入数据的维度、类型等信息进行合法性检查，如果维度或类型信息不正确，则函数返回false.

```
bool ComplexSplitter::Input(const wchar_t * port, IData * data)
{
    if (wstring(port) != L"Input" )
    	return false;
    
    if (data->GetDataType() != DataTypeComplexDouble)
    	return false;
    
    DataHelper input_data(data);
    
    auto want_real = OutportLinked(L"Real");
    auto want_imaginary = OutportLinked(L"Imaginary");
    
    //one, two and three dimension(s), ANY　DIMENSION
    auto size = static_cast<unsigned int> (input_data.GetDataSize());
    auto data_array = GetDataArray<complex<double>>(data);
    
    if (want_real)
    {
    	auto real_data = YapShared(new Yap::DoubleData(data->GetDimensions()));
    	ExtractReal(data_array, GetDataArray<double>(real_data.get()), size);
    	Feed(L"Real", real_data.get());
    }
    else if (want_imaginary)
    {
    	auto imaginary_data = YapShared(new Yap::DoubleData(data->GetDimensions()));
    	ExtractImaginary(data_array, GetDataArray<double>(imaginary_data.get()), size);
    	Feed(L"Imaginary", imaginary_data.get());
    }
    
    return true;
}

```

### 1. 开发Processor需要实现哪些接口函数？

模块接口类IProcessor一共有12个纯虚函数需要继承类实现，分别是：
- **Clone()**，返回一个当前实例的复制体。
- **GetClassId()**，返回模块类名。
- **SetClassId()**，设置模块类名。
- **GetInstanceId()**，返回模块类实例名。
- **SetInstanceId()**，设置模块类实例名。
- **Inputs()**，返回每个processor的所有输入端口，返回类型为端口容器IPortContainer类。
- **Outputs()**，返回每个processor的所有输出端口，返回类型为端口容器IPortContainer类。
- **GetProperties()**，获得属性访问接口
- **LinkProperty(const wchar_t * property_id, const wchar_t * param_id)**，将指定名称的属性与参数空间的参数相关联。
- **UpdataProperties(IPropertyContainer * params)**，接口用户调用这个函数来通知模块利用参数空间中的参数更新属性。
- **Link(const wchar_t * output, IProcessor * next, const wchar_t * next_input)**，将指定处理模块的输入端口链接到当前模块指定的输出端口上。
- **Input(const wchar_t * name, IData * data)**，向当前处理模块馈送数据。

---


---

#### 4. 开发processor有哪些默认规则？

- 虽然可以随意给端口取名字，但是一般我们默认触发processor工作的输入端口的名字为“Input”。
- 对prot和property取名字时，采用驼峰式命名法，即每个单词首字母用大写，单词与单词间没有下划线空格等符号。
