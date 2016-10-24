## Processor开发者篇
### [什么是Processor？](WhatsProcessor)
### [如何编写processor？](CodeAProcessor)
    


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
