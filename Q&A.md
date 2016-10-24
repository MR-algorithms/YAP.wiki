## Processor开发者篇
#### [什么是Processor？](WhatsProcessor)
#### [如何编写processor？](CodeAProcessor)    

#### 开发processor有哪些默认规则？
- 虽然可以随意给端口取名字，但是一般我们默认触发processor工作的输入端口的名字为“Input”。
- 对port和property取名字时，采用驼峰式命名法，即每个单词首字母用大写，单词与单词间没有下划线空格等符号。

##### [开发Processor需要实现哪些接口函数？](FunctionInIProcessor)