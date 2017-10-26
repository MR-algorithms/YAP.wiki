# Boost
* 根据自己的VS版本，下载[Boost](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/)相应的.exe文件，这里以VS2015为例，点击下载boost_1_61_0-msvc-14.0-64.exe，并把它安装在D：\boost目录下面；
* 在VS2015中打开Yap工程文件，右键PipelineUnitTests，依次选择：  
  ● properties -> configuration properties -> VC++ Directories -> Library Directories : + D:\boost\boost_1_61_0\lib64-msvc-14.0  
  ● properties -> configuration properties -> C/C++ -> Additional Include Directories ： + D:\boost\boost_1_61_0  
  ● properties -> configuration properties -> Linker -> Input -> Additional Dependencies : + libboost_unit_test_framework-vc140-mt-gd-1_61.lib

# FFTW
* 下载[FFTW](http://www.fftw.org/install/windows.html)Windows dll预编译版本（有32位和64位两个版本，根据项目需要选择），并解压到D:\fftw3目录下面；
* 在解压后的文件夹中找到libfftw3-3.def、libfftw3f-3.def和libfftw3l-3.def三个文件，并将它们拷贝到
C:\Program Files(x86)\Microsoft Visual Studio 14.0\VC\bin 目录下面（这里VS2015为默认安装路径）；
* 以管理员身份运行命令提示符，设置路径到C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin下，之后运行以下命令：
lib /machine:x64 /def:libfftw3-3.def，
lib /machine:x64 /def:libfftw3f-3.def，
lib /machine:x64 /def:libfftw3l-3.def，
以上命令是针对64位的，如果是32位的，只需将machine:x64改为machine:ix86；
* 运行完上述命令后，会在C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin下生成以下文件：
libfftw3-3.exp和libfftw3-3.lib，
libfftw3f-3.exp和libfftw3f-3.lib，
libfftw3l-3.exp和libfftw3l-3.lib.
* 在D：\fftw3目录下面新建两个文件夹，分别为include和lib，将上面生成的libfftw3-3.lib、libfftw3f-3.lib和libfftw3l-3.lib三个文件拷贝到D:\fftw3\lib目录下，把下载的解压文件里面fftw3.h拷贝到D:\fftw3\include目录下，并且把解压文件里libfftw3-3.dll、libfftw3f-3和libfftw3l-3三个文件拷贝到项目生成的.exe文件所在目录；
* 在VS2015中打开Yap工程文件，右键BasicRecon，依次选择：  
  ● properties -> configuration properties -> VC++ Directories -> Library Directories : + D:\fftw3\lib  
  ● properties -> configuration properties -> C/C++ -> Additional Include Directories ： + D:\fftw3\include  
  ● properties -> configuration properties -> Linker -> Input -> Additional Dependencies : + libfftw3-3.lib、libfftw3f-3.lib和libfftw3l-3.lib

# Armadillo
* 下载最新的[Armadillo](http://arma.sourceforge.net/download.html)压缩文件armadillo-7.200.2，并把它解压到D:\Armadillo下；
* 下载底层矩阵运算库[BLAS](http://cs2.swfc.edu.cn/~zyl/?p=816)和[LAPACK](http://cs2.swfc.edu.cn/~zyl/?p=816)，在该网页下面有链接，其中有不同的版本，这里下载64位的Debug版，将它解压到D：\Armadillo\armadillo-7.200.2目录下；
* 在VS2015中打开Yap工程文件，右键BasicRecon，依次选择：  
  ● properties -> configuration properties -> VC++ Directories -> Library Directories : + D:\Armadillo\armadillo-7.200.2\LAPACK_Debug_x64  
  ● properties -> configuration properties -> C/C++ -> Additional Include Directories ： + D:\Armadillo\armadillo-7.200.2\include  
  ● properties -> configuration properties -> Linker -> Input -> Additional Dependencies : + blas_win64_MTd.lib；lapack_win64_MTd.lib  
* 把D:\Armadillo\armadillo-7.200.2\LAPACK_Debug_x64里面的blas_win64_MTd.dll和lapack_win64_MTd.dll拷贝到项目生成的.exe文件所在目录下。

# Log4cplus
* 下载[log4cplus](https://sourceforge.net/projects/log4cplus/files/)。这里以版本[log4cplus-2.0.0-rc1](https://sourceforge.net/projects/log4cplus/files/log4cplus-stable/2.0.0/)为例。
* 解压。这里以解压到D:\ThirdParty\log4cplus-2.0.0-rc1目录下为例。
* 编译。在根目录下找到msvc14文件夹，打开项目log4cplus.sln，编译里面的项目log4cplus（用于生成动态库log4cplusD.dll、log4cplusD.lib）和log4cplusS（用于生成静态库log4cplusSD.lib）；编译完成后，在D:\ThirdParty\log4cplus-2.0.0-rc1目录下新建lib文件夹，将log4cplusD.lib和log4cplusSD.lib拷贝到lib文件夹中。  
**PS**：在编译的时候注意Character Set选项应和使用连接库的项目保持一致（该选项在Property -> Configuration Properties -> General里）
* 使用。在需要使用到log4cplus的项目运行路径下添加log4cplus.dll；在project的properties里添加配置：  
  ● properties -> configuration properties -> VC++ Directories -> Include Directories : +D:\ThirdParty\log4cplus-2.0.0-rc1\include  
  ● properties -> configuration properties -> VC++ Directories -> Library Directories : +D:\ThirdParty\log4cplus-2.0.0-rc1\lib  
  ● properties -> configuration properties -> C/C++ -> Additional Include Directories ： +D:\ThirdParty\log4cplus-2.0.0-rc1  
  ● properties -> configuration properties -> Linker -> Input -> Additional Dependencies : +log4cplusD.lib  