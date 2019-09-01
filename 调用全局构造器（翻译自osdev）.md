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

## 在内核中使用crti.o、crtbegin.o、crtend.o和crtn.o

在内核中，你不能使用用户空间的C语言库，不过也许可以使用特定的内核C语言库，或者根本就不能用。编译器会提供crtbegin.o和crtend.o，但是C语言库通常会提供crti.o和crtn.o，在这里自然就无法提供了。内核应该实现他自己的crti.o和crtn.o，即使与用户空间的libc版本完全一致。内核使用-nostdlib（相当于-nodefaultlibs -nostartfiles）参数链接时不会自动链接crt*.o文件，-nostartfiles参数告诉编译器我们自己在crtbegin.o和crtend.o文件中设置程序初始化过程，也就是需要我们手动在命令行添加crti.o、crtbegin.o、crtend.o和crtn.o。由于crti.o和crtn.o文件是我们自己写的，所以直接设置就好，然而crtbegin.o和crtend.o是编译器提供的，我们需要找到文件所在目录，幸好GCC提供了方法。通过

`i686-elf-gcc $CFLAGS -print-file-name=crtbegin.o`

可以打印出crtbegin.o和crtend.o的正确路径（ABI兼容$CFLAGS选项），在makefile中可以这样设置：

```makefile
CRTBEGIN_OBJ:=$(shell $(CC) $(CFLAGS) -print-file-name=crtbegin.o)
CRTEND_OBJ:=$(shell $(CC) $(CFLAGS) -print-file-name=crtend.o)
```

实际构建系统可以这样使用：

```makefile
OBJS:=foo.o bar.o
 
CRTI_OBJ=crti.o
CRTBEGIN_OBJ:=$(shell $(CC) $(CFLAGS) -print-file-name=crtbegin.o)
CRTEND_OBJ:=$(shell $(CC) $(CFLAGS) -print-file-name=crtend.o)
CRTN_OBJ=crtn.o
 
OBJ_LINK_LIST:=$(CRTI_OBJ) $(CRTBEGIN_OBJ) $(OBJS) $(CRTEND_OBJ) $(CRTN_OBJ)
INTERNAL_OBJS:=$(CRTI_OBJ) $(OBJS) $(CRTN_OBJ)
 
myos.kernel: $(OBJ_LINK_LIST)
	$(CC) -o myos.kernel $(OBJ_LINK_LIST) -nostdlib -lgcc
 
clean:
	rm -f myos.kernel $(INTERNAL_OBJS)
```

一定记得链接顺序不能错，否则会有奇怪bug。

然后内核的_init和_fini函数会被链接到boot.o（或者其他名字的内核主程序）中，然后才会把控制权传给kernel_main（名字而已），请注意此时内核可能根本没有完成初始化，此时你只能在全局构造器中做一些操作。另外，_fini函数可能永远都不会执行，因为操作系统还会一直执行，而当操作系统关掉时，再去执行他根据没有价值，直接重置处理器就行了。可能在初始化的时候去设置一个kernel_early_main的函数来初始化堆、日志和其他内核功能更有价值，那么boot.o可以调用kernel_early_main，再调用_init，最后调用kernel_main。这个类似于用户空间的工作方式，crt0.o调用_initialize_c_library，再调用_init，最后调用exit(main(argc,argv))。

## 在用户空间使用crti.o、crtbegin.o、crtend.o和crtn.o

在用户空间使用很简单，编译器会自动按照正确的顺序链接他们，编译器始终会提供crtbegin.o和crtend.o，你的C语言库会提供crt0.o、crti.o和crtn.o，如果你选择特定系统的编译器工具链，可能需要修改程序入口名称（通常是_start），修改crt*.o文件的路径，甚至通过设置STARTFILE_SPEC和ENDFILE_SPEC来修改使用的文件名和链接顺序。当你创建用户空间时，值得去创建一个特定系统的编译工具链，因为他能让你精确的控制这些所有过程。

## x86（32-bit）
在x86平台实现很容易，你只需定义两个函数，crti.o和crtn.o，然后在你的C语言库或者内核使用。你接下来就可以调用_init执行初始化操作，调用_fini执行销毁操作（一般在crt0.o或者my-kernel-boot-object.o完成）

```asm
/* x86 crti.s */
.section .init
.global _init
.type _init, @function
_init:
	push %ebp
	movl %esp, %ebp
	/* gcc will nicely put the contents of crtbegin.o's .init section here. */

.section .fini
.global _fini
.type _fini, @function
_fini:
	push %ebp
	movl %esp, %ebp
	/* gcc will nicely put the contents of crtbegin.o's .fini section here. */
```

```asm
/* x86 crtn.s */
.section .init
	/* gcc will nicely put the contents of crtend.o's .init section here. */
	popl %ebp
	ret

.section .fini
	/* gcc will nicely put the contents of crtend.o's .fini section here. */
	popl %ebp
	ret
```

## x86_64（64-bit）
x86_64平台的系统ABI与32位类似，我们只需提供头和尾函数，即crti.o和crtn.o，其他的有编译器来插入，即用crtbegin.o和crtend.o插入_init和_fini函数。

```asm
/* x86_64 crti.s */
.section .init
.global _init
.type _init, @function
_init:
	push %rbp
	movq %rsp, %rbp
	/* gcc will nicely put the contents of crtbegin.o's .init section here. */

.section .fini
.global _fini
.type _fini, @function
_fini:
	push %rbp
	movq %rsp, %rbp
	/* gcc will nicely put the contents of crtbegin.o's .fini section here. */
```

```asm
* x86_64 crtn.s */
.section .init
	/* gcc will nicely put the contents of crtend.o's .init section here. */
	popq %rbp
	ret

.section .fini
	/* gcc will nicely put the contents of crtend.o's .fini section here. */
	popq %rbp
	ret
```

## ARM（BPABI）

在这种情况下略有不同，该系统ABI要求使用.init_array和.fini_array段，而不是.init和.fini段，也就是说跨平台编译器提供的crtbegin.o和crtend.o不会插入到.init和.fini段中，如果依然按照Intel/AMD系统的方式，会造成_init和_fini函数是空的。你的交叉编译器实际上默认会提供crti.o和crtn.o对象，但是受到ABI影响，_init和_fini函数不会执行任何操作。

解决办法是要你自己把crti.o插入到.init_array段并把crtn.o插入到.fini_array段。本例中可以用C来写crti.o和crtn.o，因为我们肯定会写完整的函数，这些文件会像内核的其他文件一样编译使用。

```c
/* crti.c for ARM - BPABI - use -std=c99 */
typedef void (*func_ptr)(void);
 
extern func_ptr _init_array_start[0], _init_array_end[0];
extern func_ptr _fini_array_start[0], _fini_array_end[0];
 
void _init(void)
{
	for ( func_ptr* func = _init_array_start; func != _init_array_end; func++ )
		(*func)();
}
 
void _fini(void)
{
	for ( func_ptr* func = _fini_array_start; func != _fini_array_end; func++ )
		(*func)();
}
 
func_ptr _init_array_start[0] __attribute__ ((used, section(".init_array"), aligned(sizeof(func_ptr)))) = { };
func_ptr _fini_array_start[0] __attribute__ ((used, section(".fini_array"), aligned(sizeof(func_ptr)))) = { };
```

```c
/* crtn.c for ARM - BPABI - use -std=c99 */
typedef void (*func_ptr)(void);
 
func_ptr _init_array_end[0] __attribute__ ((used, section(".init_array"), aligned(sizeof(func_ptr)))) = { };
func_ptr _fini_array_end[0] __attribute__ ((used, section(".fini_array"), aligned(sizeof(func_ptr)))) = { };
```

另外，如果你使用构造器/析构器的优先级，编译器将会优先附加在段名上，连接器脚本会对他们进行排序，因此你必须添加下面的链接器脚本。注意我们必须特别处理crtio.o和crtn.o，因为我们需要按正确顺序放置符号。或者，可以从链接脚本自己设置这些符号_init_array_start、_init_array_end、_fini_array_start、_fini_array_end。

```ld
/* Include the list of initialization functions sorted. */
.init_array :
{
    crti.o(.init_array)
    KEEP (*(SORT(EXCLUDE_FILE(crti.o crtn.o) .init_array.*)))
    KEEP (*(EXCLUDE_FILE(crti.o crtn.o) .init_array))
    crtn.o(.init_array)
}

/* Include the list of termination functions sorted. */
.fini_array :
{
    crti.o(.fini_array)
    KEEP (*(SORT(EXCLUDE_FILE(crti.o crtn.o) .fini_array.*)))
    KEEP (*(EXCLUDE_FILE(crti.o crtn.o) .fini_array))
    crtn.o(.fini_array)
}
```

## CTOR/DTOR

执行全局构造器/析构器的另一种方法是手动执行.ctors/.dtors符号（假设您有自己的ELF加载器，请参考ELF_Tutorial）。 一旦将每个ELF文件加载到内存中，并且所有符号都已解析并重新定位，您就可以使用.ctors/.dtors手动执行全局构造器/析构器（显然，同样适用于.init_array和.fini_array）。 为此，您必须首先找到.ctors/.dtors部分的头：

```c
for (i = 0; i < ef->ehdr->e_shnum; i++)
{
    char name[250];
    struct elf_shdr *shdr;
 
    ret = elf_section_header(ef, i, &shdr);
    if (ret != ELF_SUCCESS)
        return ret;
 
    ret = elf_section_name_string(ef, shdr, &name);
    if (ret != BFELF_SUCCESS)
        return ret;
 
    if (strcmp(name, ".ctors") == 0)
    {
        ef->ctors = shdr;
        continue;
    }
 
    if (strcmp(name, ".dtors") == 0)
    {
        ef->dtors = shdr;
        continue;
    }
}
```

现在您已经拥有.ctors/.dtors节的头，您可以使用以下方法解析每个构造器。 请注意，.ctors/.dtors是一个指针列表（ELF32为32位，ELF64为64位）。 每个函数指针都必将执行。

```c
typedef void(*ctor_func)(void);
 
for(i = 0; i < ef->ctors->sh_size / sizeof(void *); i++)
{
    ctor_func func;
    elf64_addr sym = 0;
 
    sym = ((elf64_addr *)(ef->file + ef->ctors->sh_offset))[i];
    func = ef->exec + sym;
    func();
 
    /* elf->file is the char * that stores the ELF file that your working with. Could be binary or shared library */
    /* elf->exec is the char * that stores the location in memory that the ELF file have been loaded to, and and reloacted */
}
```

如果你在.ctors/.dtors中只有一个条目，不要感到惊讶。 至少在x86_64上，GCC在一组函数中会添加名为_GLOBAL__sub_I_XXX和_GLOBAL__sub_D_XXX的函数，这两个函数实际上会调用_Z41__static_initialization_and_destruction_0ii，然后他再去为你调用每个构造函数。 添加更多全局定义的构造函数/析构函数将导致此函数增长，而不是.ctors/.dtors。

## 稳定性问题

如果不调用GCC提供的构造函数/析构函数，GCC将会在x86_64环境的某些条件下产生段错误。 以此为例：

```c
class A
{
    public: 
        A() {}
};
 
A g_a;
 
void foo(void)
{
    A *p_a = &g_a;
    p_a->anything();     // <---- segfault
}
```

似乎GCC使用构造函数/析构函数初始化程序不仅仅是调用每个全局类的构造函数/析构函数。 执行.ctors/.dtors中定义的函数不仅初始化所有构造函数/析构函数，而且解析了这些类型的段错误（上面只是解析许多段错误中的一个例子）。 据我所知，当存在全局定义的对象时，GCC也可能创建“.data.rel.ro”，这是GCC需要处理的另一个重定位表。 它被标记为PROGBITS而不是REL/RELA，这意味着ELF加载程序不会为你进行重定位。 相反，执行.ctors中定义的函数将执行_Z41__static_initialization_and_destruction_0ii，它才会为我们执行重定位。

# Clang

注意：由于Clang试图在很大程度上与GCC兼容，因此可以很容易调整。

据我所知，clang不要求你在传递给链接器的对象中指定正确的crt{begin，end}.o，只要指定crt[in].o正确的位置即可。 clang能够输出到许多目标，并不总是有一个可用的crt{begin，end}.o在手边，它似乎以某种方式按需编译。 调用_init似乎也不是必需的。 对_init的额外调用不会执行两次，因此手动调用仍然是安全的。

总之，为了从GCC调整到clang，你只需要从链接器行中取出crt{begin，end}.o就足矣。

# 其他编译器/平台

如果此处未列出你的编译器或系统ABI，则需要手动查阅相应的文档。