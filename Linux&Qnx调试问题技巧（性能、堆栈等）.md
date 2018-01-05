LINUX平台
1、如果系统支持gdb，则在定屏后使用gdb attach，打出当前堆栈。
2、strace，可跟踪导航进程的系统级调用，里面参数很详尽，配合gdb及其衍生物（pstack），可以精准定位到定屏问题线程间的关系
QNX平台
1、用以下命令查看当前进程状态
pidin -F "%I %h %N %J %B %K"  | grep mobilenavigator
2、导出当前的堆栈
进程查看命令 ： pidin | grep mobilenavigator，第一列的数字就是导航的PID。
dumper -d [指定目录] -p [指定进程]
例子：
dumper -d /fs/usb0/ -p 1065024

崩溃
1、有dmp文件，直接分析dmp定位问题
2、无dmp文件（或者dmp信息无法分析），先从LOG分析，崩溃前导航的动作，缩小范围，再添加相应的LOG进一步复现定位。
3、如果系统直接gdb，则可以使用gdb attach后，复现定位。

性能问题
1、整体性能问题
top -H -p [pid]，定位哪个线程占用CPU高。
2、具体操作性能问题
在对应接口代码的出入口及里面各接口的前后调用加LOG判断耗时情况，进一步缩小耗时的范围。