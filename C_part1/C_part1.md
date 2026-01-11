# C_part 1

# 一.  编译器

在整个 Linux 环境中开发能使用的编译器有

- cc     :   标准 C 的编译器
- gcc   :   GNU C 编译器
- g++   :   GNU C++ 编译器
- arm-linux-gcc   :   交叉编译工具链 ( 在 x86 平台编译程序, 在 ARM 平台运行 )

在 C 语言阶段使用的编译器是 gcc

在编译程序之后, 可能会有几种情况 :

- 终端没有提示( 编译成功 ), 没有语法错误, 产生可执行文件, 默认可执行文件名为 `a.out`
- 终端提示警告( Warning ), 有潜在问题, 显示警告信息, 但也能产生可执行文件 `a.out`
- 终端提示错误( Error ), 代码有语法错误, 显示错误信息, 不生成可执行文件

```shell
# 编译 hello.c 文件, 生成的可执行文件命名为 hello
gcc hello.c -o hello
# 编译后显示所有警告信息
gcc -Wall hello.c -o hello
```

# 二.  打印 Hello World!

```c
#include <stdio.h>  // 预处理

int main(void)
{
    printf("Hello World!");
	return 0;
}
```

1. `#` 开头的内容是预处理操作
   - 预处理包括三个操作 : 文件包含  条件编译  宏定义

2. 把一个 .c 文件编译成一个可执行文件经历的阶段有
   - 预处理  ->  编译  ->  汇编  ->  链接

![image-20260105112932617](C_part1.assets/image-20260105112932617.png)

3. 在包含头文件时, 尖括号和双引号的区别
   - 尖括号 `< >`  :  默认是从系统指定目录中查找头文件, 如果找不到则报错
   - 双引号 `" "`  :  默认从当前目录中查找头文件, 如果找不到再从系统指定目录中查找有文件, 如果找不 到则报错

在 Linux 系统中系统指定目录是  `/usr/include`

4. 在 C 语言中有字符串, 但是没有字符串类型
   - `'a'`  :  表示字符  a
   - `"abc"`  :  表示字符串  abc
   - `char ch = 'a'`  :  定义字符类型变量 ch 赋值字符 a
   - `char str[] = "Hello"`  :  定义字符数组 str 存储字符串
   - `char *str = "Hello"`  : 定义字符指针 str 指向字符串常量
   - `char *str[] = {"Hello", "World", "C"}"`  :  定义字符指针数组 str , 每个元素指向一个字符串



为什么 `char \*` 能表示字符串？

因为 C 语言的字符串约定：

1. 字符串是字符的连续序列
2. 以空字符 `'\0'` 结尾
3. 只需要知道起始地址，就能访问整个字符串

# 三.  ASCII 码

ASCII（美国信息交换标准代码）是一种字符编码标准，是基于拉丁字母的一套电脑编码系统，主要用于显示现代英语和其他西欧语言。

- 基本 ASCII 码表可以表示 `0 ~ 127` 共 128 个字符
- 扩展 ASCII 码表可以表示 `0 ~ 255` 共 256 个字符

C 语言 `char` 类型就是 ASCII 数值, 常用的有 :

- `'\0'`   0
- `'\n'`  10
- `'0'`    48
- `'A'`    65
- `'a'`    97

# 四.  转义字符

转义字符通常以 `\`  反斜杠开头

常见的转义字符

- `\0`  尾零  ->  它是字符串结束符
- `\n`  换行符  ->  将光标移动到下一行的行首
- `\r`  回车符  ->  将光标移动到当前行的行首
- `\t`  制表符 (相当于 Tab 键)  ->  将光标移动到下一个制表位, 一般为8个字符
- `\v`  垂直制表符  ->  将光标移动到下一个垂直制表位
- `\\`  反斜杠本身
- `\"`  双引号
- `\'`  单引号

```c
#include <stdio.h>
/*
	转义字符
*/
int main()
{
	// '\0' 尾零, 它是字符串结束符
	printf("Hello\0World!");  // 打印 : Hello
	printf("\n\n");

	// '\n' 换行符, 将光标移动到下一行的行首
	printf("Hello\nWorld!");  
	// 打印 :	Hello
	//	        World!
	printf("\n\n");

	// '\r' 回车符, 将光标移动到当前行的行首 
	/*
		执行过程 :
		第1步：打印 "0123456789Hello"
		控制台显示：0123456789Hello, 光标位置：在 'o' 后面

		第2步：遇到 \r, 光标移动到行首（第一个字符 '0' 的位置）

		第3步：打印 "World!"
		从光标当前位置（行首）开始覆盖：
		覆盖：World!6789Hello
		win10 终端打印完后面会有一个空格
		所有最终显示结果为：World! 789Hello
	*/
	printf("0123456789Hello\rWorld!");  // 打印 :	World! 789Hello
	printf("\n\n");

	// '\t' 制表符(相当于 Tab 键), 将光标移动到下一个制表位, 一般为8个字符
	// 制表符（Tab）不是简单地替换为固定数量的空格，而是跳到下一个制表位（通常每8个字符一个制表位）。
	// "He" 占 2 个字符, 所以 \t 会填充 6 个字符宽度到达 8
	// "o Wo" 占 4 个字符, 所以 \t 会填充 4 个字符宽度到 8 
	printf("He\tll\to Wo\trld!");  // 打印 : He      ll      o Wo    rld!
	printf("\n\n");

	// '\v' 垂直制表符, 将光标移动到下一个垂直制表位
	printf("He\vll\voWo\vrld!");	
	// 打印 : He
	//          ll
	//	          oWo
	//               rld!

	return 0;
}
```

# 五.  标准格式化

- 标准格式化并不是字符, 而是一种格式
- 该格式由 `%` 开头, 后面跟一个或多个字符组成
- 功能是告诉 `printf()` 函数如何去打印对应的数据
- 单独打印 `%` 打印不出来是因为 `%` 是占位符

## ( 1 ) 常见的格式说明符 :

#### [1] 整数类型

- `%d` (或 `%i`)  有符号十进制整数
- `%u`   无符号十进制整数
- `%o`   无符号八进制整数
- `%x`   无符号十六进制整数 ( abcdef 小写)
- `%X`   无符号十六进制整数 ( ABCDEF 大写)

```c
/*
	标准格式化 - 整数类型
*/
#include <stdio.h>

int main()
{
	printf("%d\n", 200);  // 200
	printf("%i\n", 200);  // 200
	// "200u" ( u 是 unsigned 的缩写 )表示无符号整数 200
	printf("%u\n", 200u);  // 200
	/*
		-200u 并不是 "负200的无符号版本"，而是对无符号字面量 200u 进行一元负操作，
		这会导致整数溢出，产生一个巨大的无符号数。
	*/
	printf("%u\n", -200u);  // 4294967096
	printf("%o\n", 200);  // 310
	printf("%x\n", 200);  // c8
	printf("%X\n", 200);  // C8
	
	return 0;
}
/*
	`%d` (或 `%i`)  有符号十进制整数
	`%u`   无符号十进制整数
	`%o`   无符号八进制整数
	`%x`   无符号十六进制整数 ( abcdef 小写)
	`%X`   无符号十六进制整数 ( ABCDEF 大写)
*/
```

#### [2] 浮点类型

- `%f`   十进制浮点数
- `%e`   科学计数法 ( 小写 e )
- `%E`   科学计数法 ( 大写 e )

```c
/*
	标准格式化 - 浮点类型
*/
#include <stdio.h>

int main(void)
{
    printf("%f\n", 3.1415926535);  // 3.141593
    printf("%e\n", 30.1415926535);  // 3.141593e+01
    printf("%E\n", 30.1415926535);  // 3.141593E+01

    return 0;
}
/*
	`%f`   十进制浮点数
	`%e`   科学计数法 ( 小写 e )
	`%E`   科学计数法 ( 大写 e )
*/
```

#### [3] 字符和字符串

- `%c`   单一字符
- `%s`   字符串

```c
/*
	标准格式化 - 字符和字符串
*/
#include <stdio.h>

int main(void)
{
	printf("%c\n", 'A');  // A
	printf("%s\n", "easthome");  // easthome
    
	// 只有字符和整数类型可以相互转换, 依赖于 ASCII 码表
    printf("%d\n", 'A');  // 65
    printf("%c\n", 65);  // A
	return 0;
}
/*
	`%c`   单一字符
	`%s`   字符串
*/
```

#### [4] 特殊类型

- `%p`   地址 (也可以输出变量在内存中怎么存的 )
- `%n`   写入已输出的字符数 ( 不包括尾零 )
- `%%`   百分号本身

```c
/*
	标准格式化 - 特殊类型
*/
#include <stdio.h>

int main(void)
{
    int a = 100;

    // 第二个 %p 错误地使用：传递了整数 a , 这会输出 a 的值作为地址
    printf("a = %d %p %p\n", a, &a, a);  // a = 100 0x7fffffffe8f4 0x64

    // "Hello World!\n" 共 13 个字符
    // 所以 %n 会将 13 写入 &a 指向的内存位置（即变量 a）
    // a 的值从 100 变为 13
    printf("Hello World!\n%n", &a);  // Hello World!

    printf("a = %d %p %p\n", a, &a, a);  // a = 13 0x7fffffffe8f4 0xd

    printf("%%");  // %

    return 0;
}
/*
	`%p`   地址 (也可以输出变量在内存中怎么存的 )
    `%n`   写入已输出的字符数 ( 不包括尾零 )
    `%%`   百分号本身
*/
```



## ( 2 ) 宽度和精度

```c
/*
	标准格式化 - 宽度和精度
*/
#include <stdio.h>

int main(void)
{
    // 右对齐 10 字符 ( 所以 200 前面补了 7 个空字符 )
    printf("%10d\n", 200);  //       200

    // 保留两位小数
    printf("%.2f\n", 3.1415926535);  // 3.14

    // 保留前 5 个字符
    printf("%.5s\n", "easthome");  // easth

    // 右对齐 10 字符, 同时保留两位小数
    printf("%10.2f\n", 3.14159);  //       3.14

    return 0;
}
```



## ( 3 ) 标志

```c
/*
	标准格式化 - 标志
*/
#include <stdio.h>

int main(void)
{
    printf("%d %d\n", 200, -200);  // 200  -200

    // '+'  显示正负号
    printf("%+d %+d\n", 200, -200);  // +200  -200

    // 200 前面有一个空格
    printf("[% d]\n", 200);  // [ 200]

    // 右对齐
    printf("[%10d]\n", 200);  // [       200]
    // '-'  左对齐
    printf("[%-10d]\n", 200);  // [200       ]

    // '0'  用 0 填补空白
    printf("[%010d]\n", 200);  // [0000000200]

    // '#' 可以让进制添加前缀, 八进制显示 0, 十六进制显示 0x 或 0X
    printf("%#o\n", 200);  // 0310
    printf("%#x\n", 200);  // 0xc8
    printf("%#X\n", 200);  // 0XC8

    return 0;
}
```



## ( 4 ) 长度修饰

```c
/*
	标准格式化 - 长度修饰
*/
#include <stdio.h>

int main(void)
{
    char c = 65;
    short s = 12345;
    int i = 123456789;
    long l = 1234567890L;
    long long ll = 123456789012345LL;
    // size_t 无符号整数类型, 专门用于表示对象大小、数组索引、循环计数等非负值的类型
    size_t size = sizeof(int);

    printf("char (%%hhd):     %hhd\n", c);   // char (%hhd):     65
    printf("char (%%c):       %c\n", c);     // char (%c):       A      
    printf("short (%%hd):     %hd\n", s);    // short (%hd):     12345  
    printf("int (%%d):        %d\n", i);     // int (%d):        123456789
    printf("long (%%ld):      %ld\n", l);    // long (%ld):      1234567890
    printf("long long (%%lld):%lld\n", ll);  // long long (%lld):123456789012345
    printf("size_t (%%zu):    %zu\n", size); // size_t (%zu):    4
    
    return 0;
}
```



## VT  控制码

在打印输出时, 可以给输出内容加上一些属性, 例如 : 颜色, 粗体, 下划线, 背景色等

```c
#include <stdio.h>
/*
    VT 控制码
	打印输出时给内容添加一些属性, 如: 颜色, 粗体, 下划线, 背景色等
	\33[0m  关闭所有属性
	\33[3m	斜体
	\33[4m	下划线
	\33[5m	闪烁
    ...
*/
int main(void)
{
    printf("\33[30m\33[47mHello World!\33[0m\n");
    printf("\33[31m\33[46mHello World!\33[0m\n");
    printf("\33[32m\33[45mHello World!\33[0m\n");
    printf("\33[33m\33[44mHello World!\33[0m\n");
    printf("\33[34m\33[43mHello World!\33[0m\n");
    printf("\33[35m\33[42mHello World!\33[0m\n");
    printf("\33[36m\33[41mHello World!\33[0m\n");
    printf("\33[37m\33[40mHello World!\33[0m\n");
    return 0;
}
```

![image-20260105195137122](C_part1.assets/image-20260105195137122.png)



# 六.  变量

## 1.  变量的含义

变量就是用来存储数据的 ( 数据以二进制补码形式存进内存中)

- 正数的补码等于原码
- 负数的补码等于原码符号位不变, 其他位取反+1

为什么要用补码进行存储 ?

1. 保证 0 的唯一性
   - 如果使用原码储存, 0 会有两种表示 `0` ( `0000` )  , `-0` ( `1000` )
2. 为了保证计算的准确性
   - 在计算机中减法会转变成加法的方式去计算
   - 如果使用原码计算
     - 1 - 2  ->  1 + (-2)  ->  0001 + 1010  -> 1011 -> -3 ❌
   - 使用补码计算
     - 1 - 2  ->  1 + (-2)  ->  0001 + 1110  -> 1111(补) -> 1001(原)  -> -1 ✔



## 2.  变量的定义

数据类型分为 : 基本数据类型, 复合数据类型, 结构数据类型 ...

#### [1] 基本数据类型

- 整型  signed / unsigned  short  int  long
- 实型  signed   float  double
- 字符型  signed / unsigned  char

使用 `sizeof()` 运算符可以计算数据类型占用内存的字节大小

```c
#include <stdio.h>
/*
    sizeof () 运算符  计算数据类型占用内存的字节大小
*/
int main(void)
{
    printf("%ld\n", sizeof(short));  // 2
    printf("%ld\n", sizeof(int));   // 4
    printf("%ld\n", sizeof(long));  // 8
    printf("%ld\n", sizeof(char));  // 1
    printf("%ld\n", sizeof(float));  // 4
    printf("%ld\n", sizeof(double));  // 8
    printf("%ld\n", sizeof(long long));  // 8
    printf("%ld\n", sizeof(long double));  // 16

    return 0;
}
```



## 3.  变量的存储形式

变量是以二进制补码的形式存储在内存中

```c
#include <stdio.h>

int main(void)
{
    char c = -128;

    printf("c = %d\n", c);  // c = -128
    printf("c = %p\n", c);  // c = 0xffffff80

    return 0;
}
/*
    char 类型数据范围 [-127 ~ 128] 或 [0 ~ 255] 

    signed char [-127 ~ 128]
    -128(原) 1000 0000  最高位即是符号位, 也是数据位

    unsigned char [0 ~ 255]
     255(原) 1111 1111  
*/
```



在数学领域中, 小数要比正数准确, 但在计算机世界中整数要比小数准确

尤其是在嵌入式底层驱动, 几乎不用浮点类型

例如 :   float  f  =  3.2;  在内存中存储的二进制是

- float 类型占 4 个字节, 32 bit

- 做高位第 31 位是符号位   0

- 第 30 位 ~ 第23位是整数位  0000 0011

- 第 22 位 ~ 第 0 位是小数位  0011 0011 0011 0011 0011 001

  - 0.2 * 2 = 0.4  ------  0

  - 0.4 * 2 = 0.8  ------  0

  - 0.8 * 2 = 1.6  ------  1

  - 0.6 * 2 = 1.2  ------  1

  - 0.2 * 2 = 0.4  ------  0

  - ....... 一直循环到第 0 位

    

## 4.  变量的命名规则

- 变量名以数字, 字母, 下划线组成, 不能以数字开头
- 变量名不能和 C 语言的关键字冲突
- 变量名区分大小写
- 尽量做到见名知意



## 5.  变量的使用规则

- 变量一定是先定义后使用
- 便于编译时检查错误，不同类型的变量有不同的运算要求
- 变量定义后, 内存中就分配了相应的存储单元, 分配大小和数据类型有关, 使用时千万不要越界

```c
/*
    变量
*/
#include <stdio.h>

int main(void)
{
    char c = -128;
    char a = -200;

    printf("c = %d\n", c);  // c = -128
    printf("c = %p\n", c);  // c = 0xffffff80

    printf("a = %d %p\n", a, a);  // a = 56 0x38

    return 0;
}
/*
    char 类型数据范围 [-127 ~ 128] 或 [0 ~ 255] 

    signed char [-127 ~ 128]
    -128(原) 1000 0000  最高位即是符号位, 也是数据位

    unsigned char [0 ~ 255]
     255(原) 1111 1111  


    -200 超出了 signed char [-127 ~ 128] 的范围

    short 类型的 -200
    -200(原) 1000 0000 1100 1000
    -200(补) 1111 1111 0011 1000
    存入 char
    溢出截断, 只保留低 8 位
    变成               0011 1000
    十进制             56
*/
```



## 6.  变量的初始化

```c
int i = 9527;
char c = 'A';
float f = 3.14;
```

变量的定义和变量的初始化的区别

- 变量的定义只是给变量分配了相应的存储单元, 内部存储的是垃圾值
- 变量的初始化不光是给变量分配了相应的存储单元, 并且把初始值赋值到了内部的存储空间

# 七.  scanf( )

`scanf()` 函数用于从标准输入(键盘)

- `scanf()` 双引号中只写标准化格式, 不写提示语句
- `scanf()` 双引号中不要写换行符
- `scanf()` 双引号后要的是一个地址, 变量名前要加 & 符号(取地址符)

`scanf()` 需要知道 " 往哪里写 "，& 就是告诉它 " 写在这个地址 "

- `printf()` 中用 `%f` 表示 `float` `double` 格式
- `scanf()`   中用 `%f` 表示 `float`  用  `%lf`  表示 `double` 

```c
#include <stdio.h>
/*
	scanf() 函数用于从标准输入(键盘)
	1. scanf() 双引号中只写标准化格式,不写提示语句
	2. scanf() 双引号中不要写换行符
	3. scanf() 双引号后要的是一个地址, 变量名前要加 & 符号(取地址符)

	scanf() 需要知道 "往哪里写"，& 就是告诉它 "写在这个地址"。
*/
int main(void)
{
	int year = 0, month = 0, day = 0;

	scanf("%d-%d-%d", &year, &month, &day);

	// 输入 2025-12-24
	printf("%d年%d月%d日\n", year, month, day);  // 输出 : 2025年12月24日

	return 0;
}
```

# 八.  运算符

## 1.  算数运算符

` +  -  *  /  %`

加    减    乘    除    取余 / 取模

```c
#include <stdio.h>
/*
	算术运算符
*/
int main()
{
	int a = 13, b = 7;

	printf("%d + %d = %d\n", a, b, a + b);  // 13 + 7 = 20
	printf("%d - %d = %d\n", a, b, a - b);  // 13 - 7 = 6
	printf("%d * %d = %d\n", a, b, a * b);  // 13 * 7 = 91
	printf("%d / %d = %d\n", a, b, a / b);  // 13 / 7 = 1
	printf("%d %% %d = %d\n", a, b, a % b);  // 13 % 7 = 6

	return 0;
}
```

除法中, 除数不能为 0

当 b = 0 时, 也就是除数等于 0 时 : 

![image-20260105205716536](C_part1.assets/image-20260105205716536.png)

交换两个变量的值

```c
char a = 13, b = 7;

// 第一种
char temp = a;  // temp = 13
a = b;  // a = 7
b = temp;  // b = 13

// 第二种
a = a + b;  // 13 + 7 = 19
b = a - b;  // 19 - 7 = 13
a = a - b;  // 19 - 13 = 7

// 第三种
a = a ^ b;  // a = 0000 1101 ^ 0000 0111 = 0000 1010
b = a ^ b;  // b = 0000 1010 ^ 0000 0111 = 0000 1101 = 13
a = a ^ b;  // a = 0000 1010 ^ 0000 1101 = 0000 0111 = 7
```



多位数取出每一位

```c
int num = 9527;

printf("千位 : %d\n", num / 1000);
printf("百位 : %d\n", num / 100 % 10);
printf("十位 : %d\n", num / 10 % 10);
printf("个位 : %d\n", num % 10);
```



## 2.  关系运算符

`>  <  ==  >=  <=  !=`

一个表达式经过关系运算符运算, 结果是一个真假值

- 0  为假
- 非 0  为真 ( 默认真值是 1 )

```c
#include <stdio.h>

int main(void)
{
    int a = 13, b = 7;

    printf("%d > %d\t%d\n", a, b, a > b);  // 13 > 7  1
    printf("%d < %d\t%d\n", a, b, a < b);  // 13 < 7  0
    printf("%d == %d\t%d\n", a, b, a == b);  // 13 == 7 0
    printf("%d >= %d\t%d\n", a, b, a >= b);  // 13 >= 7 1
    printf("%d <= %d\t%d\n", a, b, a <= b);  // 13 <= 7 0
    printf("%d != %d\t%d\n", a, b, a != b);  // 13 != 7 1

    return 0;
}
```



## 3.  逻辑运算符

`&&  ||  !`

- `&&`  全真才为真, 有假就是假
  - 左表达式为假, 右表达式不再计算, 直接返回假
- `||`  全假才为假, 有真就是真
  - 左表达式为真, 右表达式不再计算, 直接返回真

```c
#include <stdio.h>
/*
	逻辑运算符
	表达式经过逻辑运算符的运算后会生成一个真假值

	输入一个年份, 判断是否为闰年并输出结果
*/
int main()
{
	int year = 0;  // 定义变量存储年份+++
	scanf("%d", &year);

	if (year % 400 == 0 || (year % 4 == 0 && year % 100 != 0)) {
		printf("%d 是闰年\n", year);  // 输出闰年信息
	}
	else {
		printf("%d 是平年\n", year);  // 输出平年信息
	}

	return 0;
}
```



## 4.  赋值运算符

`=   +=   -=   *=   /=   %=  ...`

把右边的项经过计算赋值给左项

```c
int a = 10;

a *= 2 + 3;  // a = a * (2+3)
```



## 5.  位运算符

- `<<`  按位左移
- `>>`  按位右移
- `&`    按位与
- `|`    按位或
- `~`    按位取反
- `^`    按位异或

#### [1]  按位左移  按位右移

`<<`  按位左移, 移出去的舍掉, 空位补 0

```c
#include <stdio.h>  
/*
	位运算
	<<  按位左移, 空位补 0
*/
int main(void)
{
	char a = 13;
	char b = 13;
	char c = -13;

	// 补码左移 2 位
	a <<= 2; // a = a << 2
	printf("a = %d\n", a);  // 52


	// 补码左移 4 位
	b <<= 4;
	printf("b = %d\n", b);  // -48

	// 补码左移 4 位
	c <<= 4;
	printf("c = %d\n", c);  // 48


	return 0;
}
/*		 求  13 << 2
     十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
	    <<2  
	res(补)  0011 0100
	res(原)  0011 0100
	 十进制  52

-----------------------------

	     求  13 << 4
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
		<<4  
	res(补)  1101 0000
	res(原)  1011 0000
	 十进制  -48

-----------------------------

	     求  -13 << 4
	 十进制  -13
	-13(原)  1000 1101
	-13(补)  1111 0011
		<<4
	res(补)  0011 0000
	res(原)  0011 0000
	 十进制  48
*/
```

`>>`  按位右移, 空位补符号位, 正数补 0 , 负数补 1

```c
#include <stdio.h>  
/*
	位运算
	>>  按位右移, 空位补符号位
	正数补 0, 负数补 1
*/
int main(void)
{
	char a = 13;
	char b = -13;

	a >>= 4; 
	printf("a = %d\n", a);  // 1

	b >>= 4;
	printf("b = %d\n", b);  // -1

	return 0;
}
/*
	     求  13 >> 4
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
		>>4  
	res(补)  0000 0000 ( 补符号位 0 )
	res(原)  0000 0000
	 十进制  0

-----------------------------

	     求  -13 >> 4
	 十进制  -13
	-13(原)  1000 1101
	-13(补)  1111 0011
		>>4
	res(补)  1111 1111 ( 补符号位 1 )
	res(原)  1000 0001
	 十进制  -1
*/
```



#### [2]  按位与  按位或

- 按位与 `&`  全 1 才为 1 , 有 0 就是 0
- 按位或 `|`  全 0 才为 0 , 有 1 就是 1

```c
/*
	位运算符
	按位与, 按位或
	 `&`  全 1 才为 1 , 有 0 就是 0
     `|`  全 0 才为 0 , 有 1 就是 1
*/

#include <stdio.h>  

int main(void)
{
	char a = 0;
	char b = 0;
	scanf("%hhd %hhd", &a, &b);

	// 按位与
	printf("a & b = %d\n", a & b); 

	// 按位或
	printf("a | b = %d\n", a | b); 

	return 0;
}

/*
	
	     求  13 & 7
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
     十进制  7
	  7(原)  0000 0111
	  7(补)  0000 0111

	 13(补)  0000 1101
          &
      7(补)  0000 0111
	res(补)  0000 0101
	res(原)  0000 0101
	 十进制  5
-----------------------------

	     求  13 | 7
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
     十进制  7
	  7(原)  0000 0111
	  7(补)  0000 0111

	 13(补)  0000 1101
		  |
	  7(补)  0000 0111
	res(补)  0000 1111
	res(原)  0000 1111
	 十进制  15
-----------------------------

		 求  -13 & -7
	 十进制  -13
	 13(原)  1000 1101
	 13(补)  1111 0011
	 十进制  -7
	  7(原)  1000 0111
	  7(补)  1111 1001

	 13(补)  1111 0011
		  &
	  7(补)  1111 1001
	res(补)  1111 0001
	res(原)  1000 1111
	 十进制  -15
-----------------------------

		 求  -13 | -7
	 十进制  -13
	 13(原)  1000 1101
	 13(补)  1111 0011
	 十进制  -7
	  7(原)  1000 0111
	  7(补)  1111 1001

	 13(补)  1111 0011
		  |
	  7(补)  1111 1001
	res(补)  1111 1011
	res(原)  1000 0101
	 十进制  -5
*/
```



#### [3]  按位取反

所有位 1 变 0, 0 变 1

```c
/*
	按位取反
	1 变 0, 0 变 1
*/

#include <stdio.h>  

int main(void)
{
	char a = 13;
	char b = -13;

	printf("~a = %d\n", ~a);  // -14

	printf("~b = %d\n", ~b);  // 12

	return 0;
}

/*
		 求  ~13
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101

	~13(补)  1111 0010 
	~13(原)  1000 1110 
	 十进制  -14
-----------------------------

		 求  ~-13
	 十进制  -13
	-13(原)  1000 1101
	-13(补)  1111 0011
	 
   ~-13(补)  0000 1100
   ~-13(原)  0000 1100
	 十进制  12
*/
```



#### [4]  按位异或

相同为 0, 不同为 1

```c
/*
	按位异或
	相同为 0, 不同为 1
*/

#include <stdio.h>

/**
	使用位运算交换两个整数的值
	a 指向第一个整数的指针
	b 指向第二个整数的指针

	& -> 取地址 ( "给我这个变量的地址" )
	* -> 取值 ( "去这个地址里看看/改改" )
	&变量 -> 表示该变量的地址 ( 指针 )
	*指针 -> 表示该指针指向的值
 */
void swap_with_xor(char *a, char *b) {
	// 如果两个变量的地址相同直接返回 (因为如果地址相同, 那么指向的值肯定相同)
	if (a == b) return;

	// 交换两个指针指向的值
	*a ^= *b;
	*b ^= *a;
	*a ^= *b;
}

int main(void)
{
	char a = 0, b = 0;

	scanf("%hhd %hhd", &a, &b);

	printf("%d ^ %d = %d\n", a, b, a ^ b);


	printf("交换前 a = %d, b = %d\n", a , b);
	// 参数是指针地址
	swap_with_xor(&a, &b);
	printf("交换后 a = %d, b = %d\n", a, b);

	return 0;
}
/*
	
	     求  13 ^ 7
	 十进制  13
	 13(原)  0000 1101
	 13(补)  0000 1101
	 十进制  7
	  7(原)  0000 0111
	  7(补)  0000 0111

	 13(补)  0000 1101
		  ^
	  7(补)  0000 0111
	res(补)  0000 1010
	res(原)  0000 1010
	 十进制  10
-----------------------------

		 求  -13 ^ -7
	 十进制  -13
	-13(原)  1000 1101
	-13(补)  1111 0011
	十进制  -7
	 -7(原)  1000 0111
	 -7(补)  1111 1001

	-13(补)  1111 0011
		  ^
	 -7(补)  1111 1001
	res(补)  0000 1010
	res(原)  0000 1010
	 十进制  10
*/
```



#### 操作寄存器的黄金法则

- 核心原则  :  不干扰其他位
- 原理 : 
  - `|` 0 保持原值, `|` 1 强制置 1
  - `&` 1 保持原值, `&` 0 强制清 0

- 操作寄存器时, 只要操作自己要操作的位, 其他位保持不变
- 操作寄存器时, 使用按位或 `|` 给某些位置 1 ( 因为 `|` 0 能保持其他位不变 )
- 操作寄存器时, 使用按位与 `&` 给某些位清 0 ( 因为 `&` 1 能保持其他位不变 )
- 操作寄存器时, 如果操作多个位, 一定要先清 0 后赋值
- 口诀
  - 置 1 用或**，**清 0 用与取反
  - 改多位，先清 0，后赋值
  - 不碰无关位，保持原状态


例题 :

(1)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 3 位置 1

```
         1(原)  0000 0000 0000 0000 0000 0000 0000 0001
         1(补)  0000 0000 0000 0000 0000 0000 0000 0001
           <<3
          1<<3  0000 0000 0000 0000 0000 0000 0000 1000
	         |
         寄存器  xxxx xxxx xxxx xxxx xxxx xxxx xxxx #xxx
寄存器 | (1<<3)  xxxx xxxx xxxx xxxx xxxx xxxx xxxx 1xxx

结果为  GPIOA_MODER |= (1<<3)
```
(2)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 4 位清 0

```
			1(原)  0000 0000 0000 0000 0000 0000 0000 0001
			1(补)  0000 0000 0000 0000 0000 0000 0000 0001
			  <<4
			 1<<4  0000 0000 0000 0000 0000 0000 0001 0000
           ~(1<<4)  1111 1111 1111 1111 1111 1111 1110 1111
		        &
		   寄存器  xxxx xxxx xxxx xxxx xxxx xxxx xxx# xxxx
  寄存器 & ~(1<<4)  xxxx xxxx xxxx xxxx xxxx xxxx xxx0 xxxx

结果为  GPIOA_MODER &= ~(1<<4)
```

(3)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 7 位置 1

```
			1(原)  0000 0000 0000 0000 0000 0000 0000 0001
			1(补)  0000 0000 0000 0000 0000 0000 0000 0001
			  <<7
			 1<<7  0000 0000 0000 0000 0000 0000 1000 0000
				|
		   寄存器  xxxx xxxx xxxx xxxx xxxx xxxx #xxx xxxx
     寄存器 | 1<<7  xxxx xxxx xxxx xxxx xxxx xxxx 1xxx xxxx

结果为  GPIOA_MODER |= 1<<7
```

(4)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 8 位清 0

```
			1(原)  0000 0000 0000 0000 0000 0000 0000 0001
			1(补)  0000 0000 0000 0000 0000 0000 0000 0001
			  <<8
			 1<<8  0000 0000 0000 0000 0000 0001 0000 0000
		  ~(1<<8)  1111 1111 1111 1111 1111 1110 1111 1111
                &
		   寄存器  xxxx xxxx xxxx xxxx xxxx xxx# xxxx xxxx
  寄存器 & ~(1<<8)  xxxx xxxx xxxx xxxx xxxx xxx0 xxxx xxxx

结果为  GPIOA_MODER &= ~(1<<8)
```

(5)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 15 14 13 12 位变为 1010

```
		     先清 0
		     15(原)  0000 0000 0000 0000 0000 0000 0000 1111
		     15(补)  0000 0000 0000 0000 0000 0000 0000 1111
			   <<12
		     15<<12  0000 0000 0000 0000 1111 0000 0000 0000
	      ~(15<<12)  1111 1111 1111 1111 0000 1111 1111 1111
				  &
		     寄存器  xxxx xxxx xxxx xxxx #### xxxx xxxx xxxx
  寄存器 & ~(15<<12)  xxxx xxxx xxxx xxxx 0000 xxxx xxxx xxxx


              再赋值
		     10(原)  0000 0000 0000 0000 0000 0000 0000 1010
		     10(补)  0000 0000 0000 0000 0000 0000 0000 1010		
			   <<12
		     10<<12  0000 0000 0000 0000 1010 0000 0000 0000
		          |
		     寄存器  xxxx xxxx xxxx xxxx 0000 xxxx xxxx xxxx
  寄存器 | ~(10<<12)  xxxx xxxx xxxx xxxx 1010 xxxx xxxx xxxx
  
结果为  GPIOA_MODER &= ~(15<<12)
       GPIOA_MODER |= ~(10<<12)
```

(6)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 9 位取出( 只要第 9 位 )

```
		   寄存器  xxxx xxxx xxxx xxxx xxxx xx#x xxxx xxxx
              >>9  xxxx xxxx xxxx xxxx xxxx xxxx xxxx xxx#
       寄存器 >> 9  xxxx xxxx xxxx xxxx xxxx xxxx xxxx xxx#
	            &
            1(补)  0000 0000 0000 0000 0000 0000 0000 0001
 (寄存器 >>9) & 1  0000 0000 0000 0000 0000 0000 0000 000#
 
 结果为  int result = (GPIOA_MODER >> 9) & 1
 (GPIOA_MODER 只是参与了运算, 并没有赋值, 所以寄存器 GPIOA_MODER 的值没变)
```

(7)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 14 位反转( 0 变 1, 1 变 0 )

```
			1(原)  0000 0000 0000 0000 0000 0000 0000 0001
			1(补)  0000 0000 0000 0000 0000 0000 0000 0001
			 <<14
			1<<14  0000 0000 0000 0000 0100 0000 0000 0000
                 ^
		    寄存器  xxxx xxxx xxxx xxxx x#xx xxxx xxxx xxxx
   寄存器 ^ (1<<14)  xxxx xxxx xxxx xxxx x(~#)xx xxxx xxxx xxxx

结果为  GPIOA_MODER ^= 1<<14
```

(8)  已知有一个 32bit 的寄存器 GPIOA_MODER, 现在想要把这个寄存器的第 15 位是否为 1

```
		    寄存器  xxxx xxxx xxxx xxxx #xxx xxxx xxxx xxxx
         寄存器>>15  xxxx xxxx xxxx xxxx xxxx xxxx xxxx xxx#
                 &
              1(补)  0000 0000 0000 0000 0000 0000 0000 0001
    (寄存器>>15) & 1  0000 0000 0000 0000 0000 0000 0000 0001
    
结果为  int bit15 = (寄存器>>15) & 1 ? 1 : 0
```



## 6.  条件运算符 ( 三目运算符 )

` ?  :`

```c
#include <stdio.h>

int main(void)
{
    int a = 0;
    scanf("%d", &a);

    (a % 2) == 0 ? printf("%d是一个偶数!\n", a) : printf("%d是一个奇数!\n", a);
    
    return 0;
}
```

```c
#include <stdio.h>
/*
    条件运算符
*/
int main()
{
    int a = 0, b = 0;
    int max = 0;  //max变量存储a和b中的最大值

    scanf("%d %d", &a, &b);

    /*
        如果 a > b 为真, max = printf("a = %d\n", a);
        如果 a > b 为假, max = printf("b = %d\n", b);
        max 变量并不是获取的 a 和 b 的值,而是 printf(3) 的返回值

        printf() 函数的返回值是：
         · 成功时：返回打印的字符总数（包括数字、字母、空格、换行符等所有字符）
         · 失败时：返回负值
    */
    max = a > b ? printf("a = %d\n", a) : printf("b = %d\n", b);

    printf("max = %d\n", max);
    /*
        输入 13 7
        输出 a = 13
             max = 7
        "a = 13\n" 有 7 个字符
    */
    return 0;
}
```



## 7.  强制类型转换

`(数据类型)n`

强制类型转换只是把要转换的类型临时转换成指定的数据类型, 并不会永久修改

例如 : GPIOA_MODER 寄存器的地址是 `0x40011000` 现在把这个寄存器的第 3 位置 1

```c
#defind *(volatile unsigned int*)(0x40011000) GPIOA_MODER;
GPIOA_MODER |= (1 << 3);
```

在某工程中, 要求设置一绝对地址为 0xaa55 的整型变量的值为 0x55aa

```c
*(volatile unsigned int *)(0xaa55) = 0x55aa;
```



## 8.  求字节大小运算符

`sizeof()` 是一个运算符, 不是一个函数

```c
#include <stdio.h>
/*
    sizeof () 运算符  计算数据类型占用内存的字节大小
*/
int main(void)
{
    printf("%ld\n", sizeof(short));  // 2
    printf("%ld\n", sizeof(int));   // 4
    printf("%ld\n", sizeof(long));  // 8
    printf("%ld\n", sizeof(char));  // 1
    printf("%ld\n", sizeof(float));  // 4
    printf("%ld\n", sizeof(double));  // 8
    printf("%ld\n", sizeof(long long));  // 8
    printf("%ld\n", sizeof(long double));  // 16
    printf("%d\n", sizeof(size_t));  // 8 


    int a = 0;
    int byte = 0;  // 接收 sizeof() 运算的结果
    byte = sizeof(a = 9527);
    printf("a = %d byte = %d\n", a, byte);  // a = 0 byte = 4

    return 0;
}
/*
    如果 sizeof() 中写的是一个表达式, 表达式的内容不会计算
    因为 sizeof() 运算符内部只会求变量或数据类型的字节大小, 所以内部的表达式不会计算
*/
```



## 9.  自增自减运算符

`i++  i--  ++i  --i`

- `i++`  先用后自增
- `++i`  先自增后用



## 10.  逗号运算符

`,`

```c
int a = 0, b = 0;
```



## 11. 下标运算符

`[]`

```c
int arr[] = {0,1,2,3};
```



## 12.  指针运算符

见指针



## 13.  分量运算符

`.   ->`



## 14.  运算符的优先级

![PixPin_2026-01-06_15-07-51](C_part1.assets/PixPin_2026-01-06_15-07-51.png)

# 九.  分支语句

## 1.  if 语句

```c
/*
    if 语句
*/
#include <stdio.h>

int main(void)
{
    int year = 0;

    scanf("%d", &year);

    // 是闰年  ->  year % 400 = 0  ->  !(year % 400) = 1
    if ((!(year % 4) && year % 100) || !(year % 400)) {
        printf("%d年是闰年!\n", year);
    }
    else {
        printf("%d年是平年!\n", year);
    }

    return 0;
}
```

```c
#include <stdio.h>
/*
    if 语句

    在 C 语言中，if 语句的条件判断遵循以下规则：
    0 为假（false）
    任何非 0 值都为真（true）

*/
int main()
{
    printf("测试不同if条件的真假：\n");

    if (1) printf("1 为真\n");
    if (-1) printf("-1 为真\n");
    if (0) printf("0 为真\n");  // 0 为假, 不会打印
    if ("a") printf("\"a\" 为真\n");
    if ("hello") printf("\"hello\" 为真\n");
    if ("") printf("\"\" 为真\n");  // 空字符串也为真！, 会打印
    if (NULL) printf("NULL 为真\n");  // NULL 相当于 0 , 为假, 不会打印

    return 0;
}
```



## 2.  switch 语句

```c
/*
    录入年月日, 计算是这一年的第几天
*/
#include <stdio.h>

int main(void)
{
    int year = 0, month = 0, day = 0;  // 分别存储录入的年 月 日
    int days = 0;  // 存储计算的结果
    int flag = 0;  // 用来标记是否是闰年( 闰年 flag=1  平年 flag=0)

    scanf("%d-%d-%d", &year, &month, &day);  // 录入年月日

    flag = (!(year % 4) && (year % 100)) || !(year % 400);
/*
    switch (month)
    {
    case 1: days += day; break;
    case 2: days += (31 + day); break;
    case 3: days += (59 + flag + day); break;
    case 4: days += (90 + flag + day); break;
    case 5: days += (120 + flag + day); break;
    case 6: days += (151 + flag + day); break;
    case 7: days += (181 + flag + day); break;
    case 8: days += (212 + flag + day); break;
    case 9: days += (243 + flag + day); break;
    case 10: days += (273 + flag + day); break;
    case 11: days += (304 + flag + day); break;
    case 12: days += (334 + flag + day); break;
    }
*/
    switch (month)
    {
    case 12: days += 30;
    case 11: days += 31;
    case 10: days += 30;
    case 9: days += 31;
    case 8: days += 31;
    case 7: days += 30;
    case 6: days += 31;
    case 5: days += 30;
    case 4: days += 31;
    case 3: days += (28 + flag);
    case 2: days += 31;
    case 1: days += day;
    }

    printf("%d年%d月%d日是这一年的第%d天!\n", year, month, day, days);

    return 0;
}
/*
    2026-12-31
    2026年12月31日是这一年的第365天!

    2000-12-31
    2000年12月31日是这一年的第366天!
*/
```



## 3.  for 循环

```c
/*
	打印五子棋棋盘
*/
#include <stdio.h>

int main(void)
{
	printf("0");

	for (int i = 1; i <= 15; i++) {
		printf(" %X", i);
	}

	printf("\n");

	for (int i = 1; i <= 15; i++) {

		printf("%X ", i);

		for (int j = 1; j <= 15; j++) {
			printf("+ ");
		}

		printf("\n");
	}

	return 0;
}
/*
	输出 :

	0 1 2 3 4 5 6 7 8 9 A B C D E F
	1 + + + + + + + + + + + + + + +
	2 + + + + + + + + + + + + + + +
	3 + + + + + + + + + + + + + + +
	4 + + + + + + + + + + + + + + +
	5 + + + + + + + + + + + + + + +
	6 + + + + + + + + + + + + + + +
	7 + + + + + + + + + + + + + + +
	8 + + + + + + + + + + + + + + +
	9 + + + + + + + + + + + + + + +
	A + + + + + + + + + + + + + + +
	B + + + + + + + + + + + + + + +
	C + + + + + + + + + + + + + + +
	D + + + + + + + + + + + + + + +
	E + + + + + + + + + + + + + + +
	F + + + + + + + + + + + + + + +
*/
```



## 3.  while 循环

```c
/*
	while 循环

	输入一个整数, 输出它的反序数
	如 : 12345 -> 54321
*/
#include <stdio.h>

int main(void)
{
	int n = 0;
	scanf("%d", &n);

	int res = 0;
	while (n > 0) {
		res = n % 10 + res * 10;
		n /= 10;
	}

	printf("%d", res);
	return 0;
}
```



## 4.   do while 循环

- do while 循环是先执行循环语句, 在执行循环条件
- do while 循环至少会执行一次循环语句

```c
/*
	do while 循环

    至少执行一次循环
*/
#include <stdio.h>

int main(void)
{
    int i = 1;  // 循环变量
    int sum = 0;  // 存储计算的总和

    do
    {
        sum += i++;
    } while (i <= 100);

    printf("sum = %d\n", sum);

    return 0;
}
```

# 十.  随机数

`int rand ()` 

- 头文件  `#include <stdlib.h>`
- 产生 `[ 0 ~ RAND_MAX ]` 之间的随机数
- 无参数

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int a = 0;  //循环变量
    int i = 0;  //存储获取到的随机数

    for (a = 0; a < 5; a++)
    {
        i = rand() % 1000;  // 0 - 999
        i = rand() % 90 + 10;  // 10 - 99
        i = rand() % 100 - 50;  // -50 - 49
        printf("i = %d\n", i);
    }

    return 0;
}
```



- 给定相同的种子，`rand() ` 会产生完全相同的随机数序列
- `srand()` 让产生的随机数变化
- `time ()` 获取当前时间的秒数 ( 时间戳 )
- `getpid()` 获取当前进程的 ID 号

```c
#include <stdio.h>
#include <stdlib.h>  // rand()  srand() 的头文件
#include <time.h>  // time() 的头文件
#include <unistd.h>  // getpid() 的头文件

int main(void)
{
	int a = 0;  // 循环变量
	int i = 0;  // 存储获取到的随机数

	//srand(time(NULL));  // 把时间戳作为随机种子
	srand(time(NULL) + getpid());  // 把当前调用进程的 ID 号 + 时间作为随机种子使用

	for (a = 0; a < 5; a++)
	{
		//i = rand() % 1000;
		//i = rand() % 90 + 10;
		i = rand() % 100 - 50;
		printf("i = %d\n", i);
	}

	return 0;
}

/*
	rand() 函数生成的是一系列可预测的数值序列

	给定相同的种子，rand() 会产生完全相同的随机数序列
	这保证了程序的可重复性（对调试有用）

	相同种子产生相同序列
	srand(123);  // 种子固定
	rand(); rand(); rand();  // 总是相同的三个数


	如果不调用 srand()：
	系统会默认使用种子 1（srand(1)）
	每次程序运行都会得到相同的随机数序列

	没有 srand()，每次运行输出相同
	for (int i = 0; i < 3; i++) {
		printf("%d ", rand());  // 总是 41, 18467, 6334...
	}

	通过使用变化的种子，让每次运行产生不同的序列：
	常用种子来源：
	srand(time(NULL));             // 使用当前时间（秒级）
	srand(getpid());               // 使用进程 ID
	srand(time(NULL) + getpid());  // 时间+进程ID，更随机


*/
```

# 十一.  跳转语句

## 1.  break 语句

- break 只能用在 switch 语句和循环语句中
- break 在循环语句, 功能是结束循环, 跳出循环语句
- break 在嵌套循环语句, 只能跳出最近的循环体

```c
/*
    break 语句

    break 只能用在 switch 语句和循环语句中
    break 在循环语句, 功能是结束循环, 跳出循环语句
    break 在嵌套循环语句, 只能跳出最近的循环体
*/

#include <stdio.h>

int main(void)
{
    int i = 0;

    for (i = 0; i < 5; i++)
    {
        if (i == 2) break;
        printf("i = %d\n", i);
    }

    return 0;
}
/*
    i = 0
    i = 1
*/
```

```c
/*
    break 在嵌套循环语句, 只能跳出最近的循环体
*/
#include <stdio.h>

int main(void)
{
    int i = 0, j = 0;

    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            if (i == 2 || j == 2) break;
            printf("(%d,%d) ", i, j);
        }
        printf("\n");
    }

    return 0;
}
/*
    (0,0) (0,1)
    (1,0) (1,1)

    (3,0) (3,1)
    (4,0) (4,1)
*/
```



## 2.  continue  语句

- continue 只能出现在循环体中
- continue 在循环体中是跳出本次循环, 进入下一次循环
- continue 在嵌套循环体中只能跳出 continue 所在的循环体中

```c
/*
    continue 语句

    continue 只能出现在循环体中
    continue 在循环体中是跳出本次循环, 进入下一次循环
    continue 在嵌套循环体中只能跳出 continue 所在的循环体中
*/

#include <stdio.h>

int main(void)
{
    int i = 0;

    for (i = 0; i < 5; i++)
    {
        if (i == 2) continue;
        printf("i = %d\n", i);
    }

    return 0;
}
/*
    i = 0
    i = 1
    i = 3
    i = 4
*/
```

```c
/*
    continue 在循环体中是跳出本次循环, 进入下一次循环
    continue 在嵌套循环体中只能跳出 continue 所在的循环体中
*/
#include <stdio.h>

int main(void)
{
    int i = 0, j = 0;

    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            if (i == 2 || j == 2)
                continue;
            printf("(%d,%d) ", i, j);
        }
        printf("\n");
    }

    return 0;
}
/*
    (0,0) (0,1) (0,3) (0,4)
    (1,0) (1,1) (1,3) (1,4)

    (3,0) (3,1) (3,3) (3,4)
    (4,0) (4,1) (4,3) (4,4)
*/
```



## 3.  goto 语句

- 在同一个代码结构中标识符不能重复
- 标识符的命名规则和变量名的命名规则相同
- goto 不能跨函数跳跃

```c
/*
    goto 功能是跳到拥有标识符的位置

    [1] 在同一个代码结构中标识符不能重复
    [2] 标识符的命名规则和变量名的命名规则相同
    [3] goto 不能跨函数跳跃

*/

#include <stdio.h>

int main(void)
{
    int i = 1;
    int sum = 0;

loop:
    if (i <= 100)
    {
        sum += i++;
        goto loop;
    }

    printf("sum = %d\n", sum);

    return 0;
}


// [3] goto 不能跨函数跳跃
void func1() {
label1:
    printf("func1\n");
}

void func2() {
    // goto label1;  // 错误：试图跳到另一个函数
}
```

```c
/*
    尽量不要使用 goto 
*/
#include <stdio.h>

int main(void)
{
    if (1){
        printf("Hello!\n");
        goto flag;
    }
    else {
    flag:
        printf("World!\n");
    }

    return 0;
}
/*
    goto flag 跳过了 else 的条件检查, 
    直接执行了 else 块内的代码，破坏了程序的结构逻辑。
*/
```



## 4.  return 语句

```c
return 常见的含义

1. 程序/函数执行状态（退出码）
   return 0;    程序 / 函数 执行成功, 没有错误

return 非0;  程序 / 函数 执行失败, 有错误
	不同的数字可以代表不同的错误类型。
	· 1 可能表示 “ 一般性错误 ”
	· 2 可能表示 “ 语法错误 ”
	等等。具体含义由操作系统或程序自己约定

2. 表示逻辑真 / 假（布尔值）
   在C语言等没有内置布尔类型的语言中，常用整数来表示逻辑值。
   return 1; -> 通常表示 "真"
   return 0; -> 通常表示 "假"

例如 : 检查是否为偶数的函数
int isEven(int number) {
	if (number % 2 == 0) {
		return 1; // 是真（是偶数）
	} else {
		return 0; // 是假（不是偶数）
	}
}

3. 表示具体的计算结果, 返回值

int add(int a, int b) {
	return a + b; // 返回两个数的和
}
```



