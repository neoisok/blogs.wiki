## windows配置c开发环境
安装mingw64提供编译器，调试器，连接器 gcc g++ gdb 等工具
在线安装可能因为网络原因安装失败，在此下载离线包解压配置环境变量即可
下载地址：https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/
![下载](https://github.com/fulj/blogs/blob/master/images/C/download_mingw64.png)
* SJLJ （setjmp / longjmp）： – 可用于32位和64位 – 不是“零成本”：即使不抛出exception，也会造成较小的性能损失（在exception大的代码中约为15％） – 允许exception遍历例如窗口callback
* DWARF （DW2，dwarf-2） – 只有32位可用 – 没有永久的运行时间开销 – 需要整个调用堆栈被启用，这意味着exception不能被抛出，例如Windows系统DLL。
* SEH （零开销exception） – 将可用于64位GCC 4.8。
配置好环境变量之后用gcc,g++,gdb等命令试试是否安装成功。
这边有个坑tasks.json中的file路径需要用双引号引起来不然会将整个路径包括目录当做目录
![filename_escape](https://github.com/fulj/blogs/blob/master/images/C/filename_escape.png)
## Mac系统配置C环境
对应windows下的gcc g++ gdb Mac下的是clang clang++ lldb 这些都是mac自带的不用安装。  
但是自带的lldb在vscode中用起来有问题，安装lldb的插件，用安装的第三方插件是可以的。
![lldb](https://github.com/fulj/blogs/blob/master/images/C/mac_LLDB_choice.jpg)