## 项目概况
YAP项目用于构建数据处理的流水线，用于医学图像的重建、后处理与可视化，尤其是用于磁共振成像图像。项目的应用领域或目标与一些开源项目或商业软件有重叠，如：
* [Gadgetorn](https://github.com/gadgetron/gadgetron)
* [BART](https://github.com/mrirecon/bart)


与上述项目相比，YAP的主要特点有：
* 基于插件的设计； 
* 支持流水线中有分支的概念，处理模块可以多输入、多输出；
* 显式地支持处理模块的属性；
* 支持系统变量空间的概念；
* 支持用脚本快速定义流水线；
* 可以图形化的方式查看或者构建重建流水线。

项目自2016年5月启动，目前还处于比较原始的阶段，主要目标是帮助团队成员熟悉基本结构与设计。

## 项目依赖的第三方开源项目
* [Boost](http://www.boost.org/)
* [FFTW](http://www.fftw.org/)
* [Armadillo](http://arma.sourceforge.net/download.html)
* [Qt](http://www.qt.io)
* [Python Interpreter](https://www.python.org/)

第三方软件的具体安装说明，可参见上述网站，或者[这里](ThirdPartyInstallation)。

## 体系结构
## 使用指南
### [Q & A](Q&A)

## 项目简介
* BasicRecon

    定义了基本的磁共振成像重建算法，其中的每一个处理模块称为一个processor。
* [Interface] (YapSdk)

    流水线插件开发所用的接口与辅助类。辅助类文件需要包含在自己的插件项目中使用。
* PipelineTest

    演示流水线组建用法的命令行程序，亦可用于查看插件相关的信息。
* PipelineUnitTests

    Basic项目的单元测试。
* PipelineConstructor

    将若干个处理模块（processor）连接起来从而构建出数据处理的流水线。

