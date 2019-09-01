全局构造器会在main函数之前执行，这就是为什么程序入口通常是_start函数，这个函数的责任是处理命令行参数、初始化标准库、运行全局构造器、退出再调用main函数，根据不同编译器这些可能有区别，但是遵循System V ABI的GCC是这个套路。

大部分平台中，全局构造器和析构器存储一系列函数指针，初始化时会遍历并执行每个函数，编译器不开放这个序列的访问权限，由编译器去考虑实现细节，你不用关系，只要顺应编译器去使用就OK。

# GCC - System V ABI 

System V ABI明确使用5个对象文件控制程序初始化，通常为crt0.o、crti.o、crtbegin.o、crtend.o和crtn.o，他们一起组成了两个特殊的函数_init和_fini，_init负责执行全局构造器和其他初始化任务，_fini负责运行全局析构器和其他终止任务。

这个模式的整个过程都是由编译器控制程序的初始化，能够帮你简化过程，但你要对编译器百依百顺。跨平台编译器会提供crtbegin.o和crtend.o，文件中封装了编译器细节，他们需要你来使用。用他们你需要自己实现crti.o和crtn.o。最后一个文件crt0.o包含了程序入口（_start)并且会调用_init函数，你的退出函数会调用_fini函数。（在内核中包含_start函数的对象文件会被作为crt0.o）

链接对象文件的例子：

`i686-elf-gcc foo.o bar.o -o program`

编译器会重写他为：

`i686-elf-ld crt0.o crti.o crtbegin.o foo.o bar.o crtend.o crtn.o`

这些文件链接时生成了_init和_fini函数，_init函数放在.init段，_fini函数放在.fini段，每个文件都为这些段提供一部分内容，通过上面的命令链接器将这些碎片融合起来。crti.o提供函数头，crtbegin.o和crtend.o提供函数体，crtn.o提供函数尾（返回语句），这些文件的链接顺序一定不能乱，否则会有奇怪的事情发生。

## C语言使用全局构造器
作为一种特殊扩展，GCC允许C设置函数作为全局构造器，想了解更多信息，可以参考编译器文档，下面是基本用法：
```c
__attribute__ ((constructor)) void foo(void)
{
	printf("foo is running and printf is available at this point\n");
}
 
int main(int argc, char* argv[])
{
	printf("%s: main is running with argc=%i\n", argv[0], argc);
}
```