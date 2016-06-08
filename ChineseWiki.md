# YAP项目中文Wiki

YAP项目用于构建数据处理的流水线，用于医学图像的重建、后处理与可视化，尤其是用于磁共振成像图像。项目的目的类似目前已经有的一些开源项目，如Gadgetron[Gadgetron](https://github.com/gedgetron/gadegetron)、[BART](https://github.com/mrirecon/bart)，但本项目也有一些自己的特点：
* 基于插件的设计； 
* 支持流水线中有分支的概念，处理模块可以多输入、多输出；
* 显式地支持处理模块的属性；
* 支持系统变量空间的概念；
* 支持用脚本快速定义流水线；
* 可以图形化的方式查看或者构建重建流水线。