---
title: linux打印栈信息方法(backtrace)
aliases: [backtrace, 栈信息, 调试]
tags: [linux, C语言, 调试]
created: 2026-03-19
---

# linux打印栈信息方法(backtrace)

```c
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>
#include <execinfo.h>

void func0(void)
{
        printf("This is func0\n");
        int *p = NULL;
        *p = 1234;
}

void func1(void)
{
        printf("This is func1\n");
        func0();
}

void func2(void)
{
        printf("This is func2\n");
        func1();
}

void dump(int signo)
{
        void *array[100];
        size_t size;
        char **strings;

        size = backtrace(array, 100);
        strings = backtrace_symbols(array, size);

        printf("Obtained %zd stacks.\n", size);
        for (int i = 0; i < size; ++i) {
                printf("%s\n", strings[i]);
        }

        free(strings);
        exit(0);
}

int main(int argc, char *argv[])
{
        printf("====segmentation fault test4============\n");

        signal(SIGSEGV, dump);

        func2();
        return 0;
}
```

## 编译

编译需要指定

```shell
gcc a.c -o a -rdynamic
```

有关于dynamic的

> gcc选项-g与-rdynamic的异同
> [gcc](http://lenky.info/tag/gcc/ "查看 gcc 中的全部文章") 的 [-g](http://lenky.info/tag/g/ "查看 g 中的全部文章") 选项是一个调试选项，在需要进行程序调试的场景下添加，让gcc把更多调试信息（也就包括符号信息）收集起来。 -g是一个编译选项，让源代码编译的过程中起作用。
> 相比-g选项， [-rdynamic](http://lenky.info/tag/rdynamic/ "查看 -rdynamic 中的全部文章") 是一个 [连接选项](http://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)，它将指示连接器把所有符号（而不仅仅只是程序已使用到的外部符号）都添加到动态符号表（即.dynsym表）里，以便那些通过 [dlopen()](http://man7.org/linux/man-pages/man3/dlopen.3.html) 或 [backtrace()](http://www.kernel.org/doc/man-pages/online/pages/man3/backtrace.3.html) 这样的函数使用。

## 执行后可查看栈信息

```shell
====segmentation fault test4============
This is func2
This is func1
This is func0
Obtained 8 stacks.
./a(dump+0x38) [0x563efc98a2a6]
/lib/x86_64-linux-gnu/libc.so.6(+0x43090) [0x7fe213d00090]
./a(func0+0x24) [0x563efc98a22d]
./a(func1+0x19) [0x563efc98a24f]
./a(func2+0x19) [0x563efc98a26b]
./a(main+0x35) [0x563efc98a382]
```

## 相关链接

[[文件读写]] [[libtracefs库源码分析]]
