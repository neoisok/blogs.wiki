在终端、模拟器或者基于文本的设备上，许多系统会在登陆提示符之前显示一个欢迎提示消息，叫做issue 存储在/etc/issue中
echo $0 显示正在使用的shell
control+w 删除一个单词
control+u 删除行
!! 执行前一条命令
cat meno
No such file or directory
^n^m^ :将上一条命令的n替换为m
cat memo
man man 通过分页程序（less）自动发送输出结果
1. 用户命令
2. 系统调用
3. 子例程
4. 设备
5. 文件格式
6. 游戏
7. 其他
8. 系统管路
9. 内核
10. 新增内容
## AWK
**内置变量**  
*  FS(Field Separator)：输入字段分隔符， 默认为空白字符
*  OFS(Out of Field Separator)：输出字段分隔符， 默认为空白字符
*  RS(Record Separator)：输入记录分隔符(输入换行符)， 指定输入时的换行符
*  ORS(Output Record Separate)：输出记录分隔符（输出换行符），输出时用指定符号代替换行符
*  NF(Number for Field)：当前行的字段的个数(即当前行被分割成了几列)
*  NR(Number of Record)：行号，当前处理的文本行的行号。
*  FNR：各文件分别计数的行号
*  ARGC：命令行参数的个数
*  ARGV：数组，保存的是命令行所给定的各参数
### 语法
awk [选项参数] 'script' var=value file(s)  
awk [options] [program] [file-list]  
或  
awk [选项参数] -f scriptfile var=value file(s)  
awk [options] -f program-file [file-list]

单引号引起来的是awk的脚本语言，为了阻止shell将awk命令解释成shell命令，要将script用单引号引起来  
如果script较长或者教复杂可以放在文件中可以减少错误和重复输入。
[菜鸟教程](https://www.runoob.com/linux/linux-comm-awk.html)
#### Q&A
awk大括号里面和外面有什么区别？  
花括号外面是执行条件或者赋值等操作，花括号里面是执行语句

