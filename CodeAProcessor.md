为了实现自己的Processor类，首先从`ProcessorImpl`派生自己的Processor类，然后编写类的构造函数，改写纯虚函数`Clone()`、`Input()`。具体步骤如下：

**1. 从类ProcessorImpl派生自己的Processor类：**

```C++
class ComplexSplitter :public ProcessorImpl
{
public:
	ComplexSplitter();
	~ComplexSplitter();

protected:
	virtual IProcessor * Clone() override;
	virtual bool Input(const wchar_t * port, IData * data) override;
    ...
};
```

**2. 编写类的构造函数**

在构造函数中调用基类的构造函数，并将Processor类的标识字符串（类名）传递给基类；调用AddInput(), AddOutput()函数，为Processor添加输入及输出端口；调用AddProperty()为处理器添加属性等。
```C++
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

```C++
Yap::IProcessor * Yap::ComplexSplitter::Clone()
{
	return new(nothrow) ComplexSplitter(*this);
}
```

**4. 编写Input()函数**

Input()函数中，处理器根据当前数据输入的端口，决定是否进行计算，并根据情况将计算的结果馈送如特定的输出端口。函数中可根据需要，对于输入数据的维度、类型等信息进行合法性检查，如果维度或类型信息不正确，则函数返回false.

```C++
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