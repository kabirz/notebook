---
title: linux C指定section方法
aliases: [section, 链接脚本, linker script]
tags: [linux, C语言, 链接]
created: 2026-03-19
---

# linux C指定section方法

## 获取user端链接脚本方法

```shell
ld --verbose > out.lds
```

## 源码（section.c）

```c
#include <stdio.h>

#define __maybe_unused	__attribute__((__unused__))
#define __section(S)	__attribute__((__section__(S)))

int a __maybe_unused __section(".ss.b") = 100;
int b __maybe_unused __section(".ss.b") = 200;


int main(int argc, char **argv)
{
	static int tmp __maybe_unused __section(".ss.b") = 300;
	static int start[0] __maybe_unused __section(".ss.a");
	static int end[0] __maybe_unused __section(".ss.c");

	for(int *s=start; s<end; s++)
		printf("item: %p, %d\n", s, s[0]);

	printf("start: %p, %d\n", start, start[0]);
	printf("end: %p\n", end);

	return 0;
}
```

## 修改链接脚本

out.lds上在.data里面加上section ss

```shell
  .data           :
  {
    *(.data .data.* .gnu.linkonce.d.*)
    *(SORT(.ss.*)) # 加入这一行
    SORT(CONSTRUCTORS)
  }
```

## 编译和执行

编译: `gcc section.c -o section -Wl,-T out.lds`

```shell
./section
item: 0x55b4857ff010, 100
item: 0x55b4857ff014, 200
item: 0x55b4857ff018, 300
start: 0x55b4857ff010, 100
end: 0x55b4857ff01c
```

## 相关链接

[[linux动态库加载]] [[文件读写]]
