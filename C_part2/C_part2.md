# C_part 2

# 十二  指针

## 1.  指针的含义

- 指针是用来存储地址的, 会把地址以二进制补码方式存储到内存中
- 但是一般会以十六进制形式展示给程序员
- 指针本质就是一个变量, 它存储的是另一个变量的地址
- 地址没有负数, 最小的地址是 `0x0` (一般使用 `NULL` 来表示地址为 `0x0` 的空间)



## 2.  指针的定义

`数据类型 指针名`

```c
char *p;
int *p
```



使用 `sizeof()` 运算符计算指针类型所占的字节大小

指针字节大小和操作系统的系统架构有关

- 64 位系统：所有指针都是占 8 字节
- 32 位系统：所有指针都是占 4 字节

原因：指针存储的是内存地址，而不是指向的对象本身。地址的大小由系统架构决定，与存储在该地址的数据类型无关。

指针存储的是内存地址，而不是指向的对象本身 意味着：

- 指针变量里存放的是一个 地址编号（比如：`0x7ffee3b45678`）
- 这个地址指向内存中的某个位置
- 这个位置存放着真正的数据对象

```c
#include <stdio.h>

int main(void)
{
    printf("sizeof(char *) = %ld\n", sizeof(char *)); 
    printf("sizeof(short *) = %ld\n", sizeof(short *));  
    printf("sizeof(int *) = %ld\n", sizeof(int *));
    printf("sizeof(long *) = %ld\n", sizeof(long *));
    printf("sizeof(float *) = %ld\n", sizeof(float *));
    printf("sizeof(double *) = %ld\n", sizeof(double *));
    printf("sizeof(void *) = %ld\n", sizeof(void *));

    return 0;
}
/*
    sizeof(char *) = 8
    sizeof(short *) = 8
    sizeof(int *) = 8
    sizeof(long *) = 8
    sizeof(float *) = 8
    sizeof(double *) = 8
    sizeof(void *) = 8
*/
```



## 3.  指针运算符

- `&`   ->   取地址运算符 ( "给我这个变量的地址" )
- `*`   ->   取值运算符 ( "去这个地址里看看/改改" )

- `&变量` -> 表示该变量的地址 ( 指针 )
- `*指针` -> 表示该指针 (地址) 指向的值

```c
int a = 5;  // 变量 a = 5
int *p = &a;  // &a 取地址, p 存储 a 的地址 ( 一级指针 )
int a_value = *p;  // 取值 *p 得到 a 的值
int **pp = &p;  // pp 存储 p 的地址 ( 二级指针（指针的指针） )
int *p_value = *pp;  // *pp = p = &a 取值 pp 得到 p 的值
a_value = **pp;  // **pp = *p = a 双重取值得到 a 的值
```

```c
#include <stdio.h>

int main(void)
{
    int i;
    int *p;

    i = 9527;
    p = &i;  // 把变量 i 的地址赋值给指针 p

    //打印
    printf("i = %d\n", i);  // 9527
    printf("&i = %p\n", &i);  // 0x7ffc65b57e2c
    printf("p = %p\n", p);  // 0x7ffc65b57e2c
    printf("*p = %d\n", *p);  // 9527

    return 0;
}
```

![1](C_part2.assets/1.png)



## 4.  指针的赋值运算

通过指针可以访问和修改它指向的变量

```c
#include <stdio.h>

int main(void)
{
    int i;
    int *p;

    i = 9527;
    p = &i;  // 把变量 i 的地址赋值给指针 p

    //打印
    printf("i = %d\n", i);  // 9527
    printf("&i = %p\n", &i);  // 0x7ffc65b57e2c
    printf("p = %p\n", p);  // 0x7ffc65b57e2c
    printf("*p = %d\n", *p);  // 9527

    *p = 1234;
    
    printf("i = %d\n", i);  // 1234
    printf("&i = %p\n", &i);  // 0x7ffc65b57e2c
    printf("p = %p\n", p);  // 0x7ffc65b57e2c
    printf("*p = %d\n", *p);  // 1234
    
    // scanf("%d", &i);
    scanf("%d", p);
    
    printf("i = %d\n", i);  // 6666
    printf("&i = %p\n", &i);  // 0x7ffc65b57e2c
    printf("p = %p\n", p);  // 0x7ffc65b57e2c
    printf("*p = %d\n", *p);  // 6666
    
    return 0;
}
```



## 5.  指针的初始化

`数据类型 指针名 = 地址`

```c
char *p = &c;
// 如果还不知道指向哪个空间, 就让指针先指向 NULL
int *p = NULL
```



## 6.  指针的使用

- 指针要先定义再使用
- 指针应当保存相应数据类型的变量地址
  - `char *`类型的指针应保存 `char` 类型的变量地址
  - `int *`类型的指针应保存 `int` 类型的变量地址

指针都是用来存储地址的, 所有指针在 64 位系统上都占 8 字节, 那为什么指针还要保存相对应数据类型的变量地址?

- 因为不同数据类型的指针, 在访问内存空间时, 访问的空间大小不同
- 访问空间的大小和指针所指向数据类型的存储大小有关

- `char *` 类型的指针应当保存 `char` 类型的变量地址, 在使用指针访问内存空间时是按照 `char` 类型的大小进行访问的, 也就是 `1` 个字节
- `int *` 类型的指针应当保存 `int` 类型的变量地址, 在使用指针访问内存空间时是按照 `int` 类型的大小进行访问的, 也就是 `4` 个字节

```c
/*
    指针的使用
    不同数据类型的指针, 在访问内存空间时, 访问的空间大小不同
    访问空间的大小和指针所指向数据类型的存储大小有关
*/
#include <stdio.h>

int main(void)
{
    int i = 200;  // int 类型的变量, 数据在内存中占 4 个字节大小
    char *p = &i;  // char * 类型的指针, 访问时以 1 个字节大小进行访问

    printf("i = %d\n", i);  // i = 200
    printf("&i = %p\n", &i);  // &i = 0x7fffffffe8ec
    printf("p = %p\n", p);  // p = 0x7fffffffe8ec
    printf("*p = %d\n", *p);  // *p = -56

    return 0;
}
/*
            i
        |--------|
        |11001000|  -> 0x1000     char *类型的指针访问 i 的内存空间时,
        |00000000|  -> 0x1001     是以 char 类型也就是 1 字节大小去访问的,
4 字节  |00000000|  -> 0x1002     所以 *p 访问的是以 0x1000 为起始 1 个字节的储存空间
        |00000000|  -> 0x1003     也就是 11001000, 并且 char *p 没有使用 unsigned, 说明是有符号类型
        |--------|                访问 11001000 最高位是符号位, 十进制结果为 -56
        |        |
        |   p    |
        |--------|  -> 0x2000
        |        | 
        |        |
        |        |
 8 字节 |        |
        | 0x1000 |
        |        |
        |        |
        |        |
        |--------|
*/
```

![2](C_part2.assets/2.png)

```c
#include <stdio.h>

int main(void)
{
    char i = 13;  // char 类型的变量, 数据占 1 个字节
    int *p = &i;  // int *类型的指针访问数据时, 是以 4 个字节进行访问空间大小的

    printf("i = %d\n", i);  // i = 13
    printf("&i = %p\n", &i);  // &i = 0x7fffffffe8ef
    printf("p = %p\n", p);  // p = 0x7fffffffe8ef
    printf("*p = %d\n", *p);  // *p = -1511667  ->  垃圾值

    return 0;
}
/*
    00001101  -> 0x1000 
    ????????
    ????????
    ????????

    *p 在访问是以 0x1000 为起始 4 个字节长度的储存空间
    访问超过了 i 范围的 3 个相邻字节, 这些字节内容都是未初始化的垃圾值
*/
```



指针可以做加减法运算( `+ - += -= ++ --` )

不同数据类型的指针在做加减法运算时, 指针所偏移的字节数是不同的

- `char *p`  偏移量为 1
- `int *p`    偏移量为 4

```c
/*
    指针的使用 - 偏移量
*/
#include <stdio.h>

int main(void)
{
    int i = 13;
    int *p = &i;

    printf("i = %d\n", i);   // i = 13
    printf("&i = %p\n", &i);  // &i = 0x7fffffffe8ec
    printf("p = %p\n", p);  // p = 0x7fffffffe8ec
    printf("*p = %d\n", *p);  // *p = 13

    p++;

    printf("i = %d\n", i);  // i = 13
    printf("&i = %p\n", &i);  // &i = 0x7fffffffe8ec
    printf("p = %p\n", p);  // p = 0x7fffffffe8f0
    printf("*p = %d\n", *p);  // *p = -16

    return 0;
}
/*
    p = 0x7fffffffe8ec
    p++ = p + sizeof(int) = 0x7fffffffe8ec + 4 = 0x7fffffffe8f0
*/
```



## 7.  特殊指针

#### [1]  空类型指针 (万能指针)

- 空类型的指针指的是 `void *` 类型的指针

- `void *` 类型的指针可以保存任意类型的变量地址

- 虽然万能指针很强大, 但是不能通过万能指针访问储存空间

  (因为万能指针访问存储空间是以 `void` 类型进行访问的, 然而 `void` 类型是空类型, 没有意义)

- 一般来说使用 `void *` 类型的指针的几种情况

  - 在做强制类型转换的时候
  - 或者在封装函数的形参的时候
  - 以及封装函数的返回值的时候



void *类型的指针, 不能访问储存空间

```c
#include <stdio.h>

int main(void)
{
    int i = 13;
    void *p = &i;

    printf("p = %p\n", p);
    printf("*p = %d\n", *p);  // 编译报错
    
    return 0;
}
```

![image-20260110183221014](C_part2.assets/image-20260110183221014.png)



#### [2]  空指针 ( NULL )

指向 NULL 的指针就是空指针

```c
int *p = NULL;  // 指针 p 是一个空指针
```

c 语言规定, 不能访问地址为 0x0 (NULL) 的空间

如果程序中试图往 0x0 地址的空间进行赋值时, 那么编译完执行后就会报段错误

```c
#include <stdio.h>

int main(void)
{
    int *p = NULL;
    
    *p = 9527;
    
    printf("*p = %d\n", *p);
    
    return 0;
}
```

![image-20260110183722417](C_part2.assets/image-20260110183722417.png)

编译器不检查段错误, 也不会检测空指针的代码, 只在执行到使用空指针的代码时会报段错误

所以在项目中出现空指针时, 在使用指针之前加一个判断, 判断是否为空指针

```c
#include <stdio.h>

int main(void)
{
    int *p = NULL;

    if(p == NULL)  //判断p指针是否是空指针
    {
        printf("ERROR MESSAGE!\n");  //打印错误信息
        return -1;  //由于使用了空指针, 结束程序, 并且返回 -1
    }
    
    *p = 9527;

    printf("*p = %d\n", *p);

    return 0;
}
```



#### [3]  野指针 (没有对象的指针就是野指针)

野指针 : 指针指向一个已被删除对象或者已释放空间的地址

```c
/*
	野指针 : 指针指向一个已被删除对象或者已释放空间的地址
*/
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
	int *p = NULL;

	p = malloc(sizeof(int));  // 开辟 4 字节的堆区空间
	if (p == NULL)  // 判断是否开辟失败
	{
        printf("开辟空间失败!\n");  //打印错误信息
        return -1;  // 由于开辟空间失败, 结束程序, 并且返回 -1
	}

    *p = 9527;

    printf("free 之前  p = %p\n", p);  // free 之前  p = 0x5555555592a0
    printf("free 之前 *p = %d\n", *p);  // free 之前 *p = 9527

    free(p);  // 释放开辟的空间 (只释放内存，不改变指针的值)

    printf("free 之后  p = %p\n", p);  // free 之后  p = 0x5555555592a0
    printf("free 之后 *p = %d\n", *p);  // free 之后 *p = 1431655769


    *p = 6666;  // 使用野指针写入已释放的内存

    printf("最后  p = %p\n", p);  // 最后  p = 0x5555555592a0
    printf("最后 *p = %d\n", *p);  // 最后 *p = 6666
}
/*
    free 之后 *p = 1431655769

    这个值 1431655769 是十六进制的 0x55555555
    这是内存释放后被填充的标记值
    在调试模式下，许多内存分配器会用特殊值填充已释放内存（如 0x55555555 或 0xdeadbeef）


    为什么输出会这样？
    释放前：地址 0x5555555592a0: [9527] ← 你的数据
    释放后：地址 0x5555555592a0: [0x55555555] ← 内存分配器的标记
*/
```

虽然使用野指针编译时不会报警告和错误, 执行后也不会报段错误

但是代码是有隐患的, 因为使用了不属于你的空间

为什么不能使用野指针 :

- 内存已被释放，属于系统内存池
- 可能已经被其他 `malloc()` 调用重新分配
- 你可能正在破坏其他变量的数据

野指针的危险性 :  可能引发程序崩溃、数据损坏或安全漏洞。



可以把野指针先变成空指针, 再通过判断空指针的方法进行避免

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = NULL;

    p = malloc(sizeof(int));  // 开辟 4 字节的堆区空间
    if (p == NULL)  // 判断是否开辟失败
    {
        printf("开辟空间失败!\n");  //打印错误信息
        return -1;  // 由于开辟空间失败, 结束程序, 并且返回 -1
    }

    *p = 9527;

    printf("free 之前  p = %p\n", p);  // free 之前  p = 0x5555555592a0
    printf("free 之前 *p = %d\n", *p);  // free 之前 *p = 9527

    free(p);  // 释放开辟的空间 (只释放内存，不改变指针的值)
    p = NULL;  // 防止使用野指针

    *p = 6666;  // p 变为了空指针, 不能给空指针赋值, 会报段错误
}

```

![image-20260110192401166](C_part2.assets/image-20260110192401166.png)

# 十三.  函数

函数就是一个功能的实现

`返回值类型 函数名(参数列表)`

```c
void *malloc(size_t size);
```

实现把十进制数转换成二进制 八进制 十六进制的函数

```c
#include <stdio.h>

void iton(int num, int base);  // 十转所有进制

int main(void)
{
	int num = 255;

	printf("\n%d 的二进制为 : 0b", num);
	iton(num, 2);  // 0b11111111

	printf("\n%d 的八进制为 : 0", num);
	iton(num, 8);  // 0377

	printf("\n%d 的十六进制为 : 0x", num);
	iton(num, 16);  // 0xFF

	return 0;
}

void iton(int num, int base)
{
	if (num == 0)  // 递归终止条件
	{
		printf("0");  // 输入的是 0 返回 0
		return;
	}

	iton(num / base, base);  // 递归先处理高位

	int digit = num % base;

	if (digit < 10)
	{
		printf("%c", '0' + digit);
	}
	else
	{
		printf("%c", 'A' + (digit - 10));
	}
}
/*
	递归

	时间线：
	↓ itox(255) 开始
		↓ 调用 itox(15)
			↓ 调用 itox(0)
			↑ itox(0) 返回（无输出）
		↑ itox(15) 继续执行 → 输出 'F'
		↑ itox(15) 返回
	↑ itox(255) 继续执行 → 输出 'F'
	↑ itox(255) 返回

	最终输出："FF"
*/
```



#### 参数的传递

参数有两种 : 形参 和 实参

参数的传递有两种 : 值传递 和 地址传递

[1]  值传递

如果功能函数只是使用实际参数的值做运算, 并不想改变实际参数的值, 就可以使用值传递

`add(a, b)`  只是用 a b 的值做加法运算, 并不改变 a b 的值
`max(a, b)`  只是用 a b 的值比较大小, 并不改变 a b 的值
`printf("a = %d\n", a)`  只是用 a 的值做打印输出, 并不改变 a 的值

[2]  地址传递

如果功能函数需要改变实际参数的值, 那么就使用地址传递

`swap(&a, &b)`  交换 a b 两个的值
`scanf("%d", &a)`  录入改变 a 的值

# 十四.  二级指针

一级指针是用来储存变量的地址

二级指针是用来储存一级指针的地址

二级指针也是指针, 所有拥有指针的所有特性

## 1.  二级指针的含义

二级指针是用来存储地址的, 会把地址以二进制补码方式存储到内存中

但是一般会以十六进制形式展示给程序员

## 2.  二级指针的定义

```c
char **p;
int **p;
```

使用 `sizeof()` 运算符计算指针类型所占的字节大小

指针字节大小和操作系统的系统架构有关

- 64 位系统：所有指针都是占 8 字节
- 32 位系统：所有指针都是占 4 字节

```c
#include <stdio.h>

int main(void)
{
    printf("sizeof(char **) = %ld\n", sizeof(char **));  // 8
    printf("sizeof(short **) = %ld\n", sizeof(short **));  // 8
    printf("sizeof(int **) = %ld\n", sizeof(int **));  // 8
    printf("sizeof(long **) = %ld\n", sizeof(long **));  // 8
    printf("sizeof(float **) = %ld\n", sizeof(float **));  // 8
    printf("sizeof(double **) = %ld\n", sizeof(double **));  // 8
    printf("sizeof(void **) = %ld\n", sizeof(void **));  // 8
    
    return 0;
}
```

## 3.  二级指针的运算符

也是 `*` 和 `&`

```c
#include <stdio.h>

int main(void)
{
    int i = 9527;
    int *p = &i;
    int **pp = &p;

    printf("i = %d\n", i);  // i = 9527
    printf("*p = %d\n", *p);  // *p = 9527
    printf("**pp = %d\n", **pp);  // **pp = 9527
    printf("--------------------\n");
    printf("&i = %p\n", &i);  // &i = 0x7fffffffe8c4
    printf("p = %p\n", p);  // p = 0x7fffffffe8c4
    printf("*pp = %p\n", *pp);  //  *pp = 0x7fffffffe8c4
    printf("--------------------\n");
    printf("&p = %p\n", &p);  // &p = 0x7fffffffe8c8
    printf("pp = %p\n", pp);  // pp = 0x7fffffffe8c8
    printf("--------------------\n");
    printf("&pp = %p\n", &pp);  //  &pp = 0x7fffffffe8d0

    return 0;
}
```



## 4.  二级指针的加减法运算

不同类型的二级指针在做加减法运算时, 二级指针的偏移量都是相同的

因为二级指针和一级指针产生关系, 一级指针的字节大小都是 8 字节, 所有二级指针的偏移量相同

```c
/*
    二级指针的加减法运算
    二级指针的偏移量都是相同的, 都是 8 字节
*/
#include <stdio.h>

void print(int *p)
{
    printf("*p = %d\n", *p);
}

void change(int **p, int *q)
{
    *p = q;
}

int main(void)
{
    int a = 13, b = 7;
    int *p = &a;

    print(p);  // *p = 13

    change(&p, &b);  // 改变 p 指针指向, 改为指向变量 b

    print(p);  // *p = 7

    return 0;
}
```

# 十五.  数组

## 1.  数组的含义

- 数组是用来存储一组相同类型的数据的
- 数组是由一个个成员组成的, 每个成员的数据类型都是相同的

## 2.  数组的定义

`数据类型 数组名 [数组长度 / 成员个数];`

```c
int arr[5];  // 定义了数组长度为 5 的 int 类型的数组 arr
char str[32];  // 定义了数组长度为 32 的 char 类型的数组 str
float buf[8];  // 定义了数组长度为 8 的 float 类型的数组 buf
```

- 数组定义的数据类型就是数组中每个成员的数据类型

- 数组名的命名规则和变量名的命名规则一致

- 在定义时需要使用下标运算符, 内部写的是数组长度

- 数组长度必须是一个非负的整数类型

  ```c
  int a = 10;
  char arr[10];  // ✔️
  short brr['A'];  // ✔️ 相当于 short brr[65];
  int crr[-10];  // ❌️  数组长度必须是一个非负数
  long drr[3.14];  // ❌️  数组长度必须是一个整数
  float err["a"];  // ❌️  数组长度必须是一个非负的整数类型
  double frr[a];  // ✔️ 因为编译器 gcc 支持这个语法, GNU C是标准的 C 扩展, 但是尽量不要这样使用
  int grr[0];  // ✔️ 将来有大用 (可变长的结构体)
  ```

  

## 3.  数组的访问

#### [1] 数组名 + 下标

- `arr[0];  arr[1];  arr[2];  arr[3];  arr[4];`

- 数组的下标是从 `0` 开始计数的

- 没有 `arr[5]` 这个成员, 如果强行使用会造成 数组越界

  (编译器是不检查数组越界的, 执行程序后会报出段错误)

```c
#include <stdio.h>

int main(void)
{
    int arr[5];

    arr[0] = 9527;
    arr[1] = 12345;
    arr[2] = 100;
    arr[3] = -50;
    arr[4] = 11;

    printf("arr[0] = %d\n", arr[0]);
    printf("arr[1] = %d\n", arr[1]);
    printf("arr[2] = %d\n", arr[2]);
    printf("arr[3] = %d\n", arr[3]);
    printf("arr[4] = %d\n", arr[4]);

    return 0;
}
/*
    arr[0] = 9527
    arr[1] = 12345
    arr[2] = 100
    arr[3] = -50
    arr[4] = 11
*/
```

```c
#include <stdio.h>

int main(void)
{
	int arr[5];
	int i = 0;

	for (i = 0; i < 5; i++) {
		arr[i] = 100 + i;
	}

	for (i = 0; i < 5; i++) {
		printf("arr[%d] = %d\n", i, arr[i]);
	}

	for (i = 0; i < 5; i++) {
		scanf("%d", &arr[i]);
	}

	for (i = 0; i < 5; i++) {
		printf("arr[%d] = %d\n", i, arr[i]);
	}

	return 0;
}
```



#### [2] 数组名 + 偏移量

`arr[0] = *(arr + 0) = *arr`    `arr[1] = *(arr + 1)`     `arr[2] = *(arr + 2)`  ....

```c
#include <stdio.h>

int main(void)
{
	int arr[5];
	int i = 0;

	//int arr_size = sizeof(arr) / sizeof(arr[0]);
	int arr_size = sizeof(arr) / sizeof(*arr);

    for (i = 0; i < arr_size; i++){
        //scanf("%d", &arr[i]);
        scanf("%d", arr + i);
    }

    for (i = 0; i < arr_size; i++){
        //printf("arr[%d] = %d\n", i, arr[i]);
        printf("*(arr + %d) = %d\n", i, *(arr + i));
    }
       
    return 0;
}
```



#### [3] 指针 + 偏移量

`arr[0] = *(p + 0) = *p`    `arr[1] = *(p + 1)`     `arr[2] = *(p + 2)`  ...

```c
#include <stdio.h>

int main(void)
{
    int arr[5];
    int size = sizeof(arr) / sizeof(arr[0]);
    int *p = arr;
    int i = 0;

    for(i = 0; i < size ; i++)
        //scanf("%d", &arr[i]);
        //scanf("%d", arr+i);
        scanf("%d", p+i);

    for(i = 0; i < size; i++)
        //printf("arr[%d] = %d\n", i, arr[i]);
        //printf("*(arr + %d) = %d\n", i, *(arr + i));
        printf("*(p + %d) = %d\n", i, *(p + i));

    return 0;
}
```



#### [4] 指针 + 下标

`arr[0] = p[0]`    `arr[1] = p[1]`     `arr[2] = p[2]` ...

```c
#include <stdio.h>

int main(void)
{
    int arr[5];
    int size = sizeof(arr) / sizeof(arr[0]);
    int* p = arr;
    int i = 0;

    for (i = 0; i < size; i++)
        //scanf("%d", &arr[i]);
        //scanf("%d", arr + i);
        //scanr("%d", p + i);
        scanf("%d", &p[i]);

    for (i = 0; i < size; i++)
        //printf("arr[%d] = %d\n", i, arr[i]);
        //printf("*(arr + %d) = %d\n", i, *(arr + i));
        //printf("*(p + %d) = %d\n", i, *(p + i));
        printf("p[%d] = %d\n", i, p[i]);

    return 0;
}
```



#### [5] 下标 + 数组名 / 指针

`arr[0] = 0[arr]`    `arr[1] = 1[arr]`     `arr[2] = 2[arr] ` ...

`arr[0] = 0[p]`    `arr[1] = 1[p]`     `arr[2] = 2[p]`  ...

```c
#include <stdio.h>

int main(void)
{
    int arr[5];
    int size = sizeof(arr) / sizeof(arr[0]);
    int* p = arr;
    int i = 0;

    for (i = 0; i < size; i++)
        //scanf("%d", &arr[i]);
        //scanf("%d", arr+i);
        //scanf("%d", p+i);
        //scanf("%d", &p[i]);
        //scanf("%d", &i[arr]);
        scanf("%d", &i[p]);

    for (i = 0; i < size; i++)
        //printf("arr[%d] = %d\n", i, arr[i]);
        //printf("*(arr + %d) = %d\n", i, *(arr + i));
        //printf("*(p + %d) = %d\n", i, *(p + i));
        //printf("p[%d] = %d\n", i, p[i]);
        //printf("%d[p] = %d\n", i, i[arr]);
        printf("%d[p] = %d\n", i, i[p]);

    return 0;
}

```



## 4.  数组的特性

#### [1] 通过 `sizeof()` 运算符查看数组的特性

- `sizeof(数组名) = 整个数组的字节大小`
- `sizeof(成员) = 一个成员的字节大小`
- `sizeof(数组名) / sizeof(成员) = 数组长度`

```c
#include <stdio.h>

int main(void)
{
    int arr[5];
    int i = 0;  // 循环变量

    int arr_size = sizeof(arr) / sizeof(arr[0]);  // 数组长度

    printf("sizeof(arr) = %ld\n", sizeof(arr));
    printf("sizeof(arr[0]) = %ld\n", sizeof(arr[0]));
    printf("sizeof(arr) / sizeof(arr[0]) = %ld\n", sizeof(arr) / sizeof(arr[0]));

    for (i = 0; i < arr_size; i++) {
        printf("sizeof(arr[%d]) = %ld\n", i, sizeof(arr[i]));
    }

    return 0;
}
/*
    sizeof(arr[0]) = 4
    sizeof(arr) / sizeof(arr[0]) = 5
    sizeof(arr[0]) = 4
    sizeof(arr[1]) = 4
    sizeof(arr[2]) = 4
    sizeof(arr[3]) = 4
    sizeof(arr[4]) = 4
*/
```



#### [2] 数组成员的地址

- 数组成员的地址是连续的
- 所以可以通过某个成员的地址进行加减法运算, 进行地址偏移, 到找到其他成员的位置

```c
#include <stdio.h>

int main(void)
{
    int arr[5];
    int arr_size = sizeof(arr) / sizeof(arr[0]);
    int i = 0;  // 循环变量

    for (i = 0; i < arr_size; i++)
        printf("&arr[%d] = %p\n", i, &arr[i]);
        
    return 0;
}
/*
    &arr[1] = 0x7fffffffe8e4
    &arr[2] = 0x7fffffffe8e8
    &arr[3] = 0x7fffffffe8ec
    &arr[4] = 0x7fffffffe8f0
*/
```



#### [3] 一维数组的数组名特性

一维数组的数组名表示的是数组首成员的地址

```c
#include <stdio.h>

int main(void)
{
    int arr[5];

    // &arr[0]  表示数组首成员地址
    printf("&arr[0] = %p\n", &arr[0]);

    // arr  表示数组首成员地址
    printf("arr = %p\n", arr);

    // &arr  表示整个数组的地址
    printf("&arr = %p\n", &arr);

    printf("----------------------------\n");
    printf("&arr[0] + 1 = %p\n", &arr[0] + 1);
    printf("arr + 1 = %p\n", arr + 1);
    printf("&arr + 1 = %p\n", &arr + 1);

    return 0;
}
/*
    &arr[0] = 0x7fffffffe8e0
    arr = 0x7fffffffe8e0
    &arr = 0x7fffffffe8e0
    ----------------------------
    &arr[0] + 1 = 0x7fffffffe8e4
    arr + 1 = 0x7fffffffe8e4
    &arr + 1 = 0x7fffffffe8f4
*/
```



#### [4] 数组名的运算

- 数组名支持加减法运算, 但是不支持 `+= -= ++ --` 这种带有赋值操作的运算
- 数组名是不可修改的左值
- 数组名是一个指针常量 (地址常量)

```c
int arr[10];
int *p = arr + 3;  // ✔️
int val = *(arr + 2);  // ✔️

arr += 2;  // ❌️ 执行报错
arr++;     // ❌️ 执行报错
```



## 5.  数组的初始化

`数组类型 数组名[数组长度] = {数组, 数值, 数值...};`

```c
int arr[5] = {11, 22, 33, 44, 55};  // 给每一个成员赋了一个初始值
int arr[5] = {0};  // 给每个成员都初始化为 0 
int arr[11] = {11};  // 只给首成员初始化为 11, 其他成员都被初始化为 0
int arr[] = {11,22,33,44,55,66,77,88,99}  // 省略了数组长度, 会把右边数值的个数当作数组长度使用
```



## 6.  数组的定义和数组的初始化的区别

- 数组的定义只是声明数组的数据类型 (里面存的是垃圾值)
- 数组的初始化是在定义的同时赋予初始值



## 7.  数组和函数

封装函数如果遇到数组需要传参时，无论是否需要修改数组成员的值，一律传数组名

```c
#include <stdio.h>

void print(int *p, int size);
void change(int p[5], int size);

void print(int *p, int size)
{
    int i = 0;

    for (i = 0; i < size; i++)
        printf("p[%d] = %d\n", i, p[i]);
}

void change(int p[5], int size)
{
    int i = 0;

    for (i = 0; i < size; i++)
        scanf("%d", p + i);
}

int main(void)
{
    int arr[5] = { 11,22,33,44,55 };
    int size = sizeof(arr) / sizeof(arr[0]);

    print(arr, size);  // 通过 print() 打印数组成员的数据

    change(arr, size);  // 通过 change() 改变数组成员的数据

    print(arr, size);  // 通过 print() 打印数组成员的数据

    return 0;
}
```

如果功能函数只是想要使用数组成员的值做操作并不想修改数组成员的值，可以在形式参数列表中加入const关键字进行修饰

const 修饰的是 read only

```c
#include <stdio.h>

void print(const int *p, int size);
void change(int p[5], int size);

void print(const int *p, int size)
{
    int i = 0;

    for(i = 0; i < size; i++)
        printf("p[%d] = %d\n", i, p[i]);
}

void change(int p[5], int size)
{
    int i = 0;

    for(i = 0; i < size; i++)
        scanf("%d", p + i);
}

int main(void)
{
    int arr[5] = {11,22,33,44,55};
    int size = sizeof(arr) / sizeof(arr[0]);

    print(arr, size);  // 通过print()打印数组成员的数据

    change(arr, size); // 通过change()改变数组成员的数据

    print(arr, size);  // 通过print()打印数组成员的数据

    return 0;
}
```

`void func(int *p);`
`void func(int p[5]);`
`void func(int p[]);`
在形式参数列表中出现了数组的样子 `int p[5]`，但是却能做 `++ +=` 等赋值运算, 所以它是指针, 不是数组

```c
#include <stdio.h>

void func(int p[5])
{
    int i = 0;
    printf("p = %p\n", p);
    p++;
    printf("p = %p\n", p);
    p += 1;
    printf("p = %p\n", p);
    printf("sizeof(p) = %ld\n", sizeof(p));
    p = &i;
}

int main(void)
{
    int arr[5] = { 11,22,33,44,55 };

    func(arr);

    return 0;
}
/*
    p = 0x7fffffffe8e0
    p = 0x7fffffffe8e4
    p = 0x7fffffffe8e8
    sizeof(p) = 8
*/
```



# 十六.  多维数组

## 1.  二维数组

可以把二维数组抽象成有行有列的储存形式, 所以二维数组更适合存储矩阵的数据 (如: 字模数据平面图形)

二维数组在内存中也是占用连续的空间

## 2.  二维数组的定义

`数组类型 数组名[行数][列数]`

```c
int arr[2][3];  // 行数和列数必须是一个非负的整数类型
```

## 3.  二维数组的访问

#### [1]  数组 + 下标

例如 : `int arr[2][3];`

`int arr[0][0]`   `int arr[0][1]`   `int arr[0][2]`
`int arr[1][0]`   `int arr[1][1]`   `int arr[1][2]`

```c
#include <stdio.h>

int main(void)
{   
    int arr[3][4]; 
    int i = 0, j = 0;
    int num = 100;
    
    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 4; j++)
        {   
            arr[i][j] = num;
            num++;
        }
    }
    
    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 4; j++)
        {   
            printf("arr[%d][%d] = %d\n", i, j, arr[i][j]);
        }
    }
    
    return 0;
}
```



#### [2]  数组名 + 偏移量

- `arr[0][0] = *(*(arr + 0) + 0)` 
  -  `*(arr + 0)` 找到第 0 行 (首行) 的地址,  `*(*(arr + 0) + 0)` 找到首行首成员的值
- `arr[1][2] = *(*(arr + 1) + 2)`   
  -  `*(arr + 1)` 找到第 1 行的地址,  `*(*(arr + 1) + 2)` 找到第 2 行第 2 个成员的地址 (从 0 开始数)

```c
#include <stdio.h>

int main(void)
{
    int arr[3][4] = {1,2,3,4,5,6,7,8,9,10,11,12};
    int i = 0, j = 0;

    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 4; j++)
        {
            //printf("arr[%d][%d] = %d\n", i, j, arr[i][j]);
            printf("*(*(arr+%d)+%d) = %d\n", i, j, *(*(arr + i) + j));
        }
    }


    return 0;
}

```



## 4.  二维数组的特性

#### [1] 通过 `sizeof()` 运算符进行计算

```c
int arr[2][5];
sizeof(arr[0][0]) = 4;  // 数组首成员的字节大小 ( 一个成员的字节大小 )
sizeof(arr[0]) = 20;  // 数组首行的字节大小 ( 一行成员的字节大小 )
sizeof(arr) = 40;  // 整个数组的字节大小 (2*5 = 10, 10*4 = 40)
sizeof(arr) / sizeof(arr[0][0]) = 10;  // 数组中成员的个数
sizeof(arr) / sizeof(arr[0]) = 2;  // 数组的行数
sizeof(arr[0]) / sizeof(arr[0][0]) = 5;  // 数组的列数
```

```c
#include <stdio.h>

int main(void)
{
	int arr[3][4];

	printf("sizeof(arr[0][0]) = %ld\n", sizeof(arr[0][0]));
	printf("sizeof(arr[0]) = %ld\n", sizeof(arr[0]));
	printf("sizeof(arr) = %ld\n", sizeof(arr));
	printf("sizeof(arr) / sizeof(arr[0][0]) = %ld\n", sizeof(arr) / sizeof(arr[0][0]));
	printf("sizeof(arr[0]) / sizeof(arr[0][0]) = %ld\n", sizeof(arr[0]) / sizeof(arr[0][0]));

	return 0;
}
/*
	sizeof(arr[0][0]) = 4
	sizeof(arr[0]) = 16
	sizeof(arr) = 48
	sizeof(arr) / sizeof(arr[0][0]) = 12
	sizeof(arr[0]) / sizeof(arr[0][0]) = 4
*/
```



#### [2] 二维数组成员的地址

- 二维数组在内存中也是占用连续的空间
- 可以通过某个成员的地址进行加减法运算, 进行地址偏移, 到找到其他成员的位置

```c
#include <stdio.h>

int main(void)
{
    int arr[3][4];
    int i = 0, j = 0;

    for (i = 0; i < 3; i++)
    {
        for (j = 0; j < 4; j++)
        {
            printf("&arr[%d][%d] = %p\n", i, j, &arr[i][j]);
        }
    }

    return 0;
}
/*
    &arr[0][1] = 0x7fffffffe8c4
    &arr[0][2] = 0x7fffffffe8c8
    &arr[0][3] = 0x7fffffffe8cc
    &arr[1][0] = 0x7fffffffe8d0
    &arr[1][1] = 0x7fffffffe8d4
    &arr[1][2] = 0x7fffffffe8d8
    &arr[1][3] = 0x7fffffffe8dc
    &arr[2][0] = 0x7fffffffe8e0
    &arr[2][1] = 0x7fffffffe8e4
    &arr[2][2] = 0x7fffffffe8e8
    &arr[2][3] = 0x7fffffffe8ec
*/
```



#### [3] 二维数组的数组名的特性

二维数组的数组名相当于是数组首行的地址

```c
#include <stdio.h>

int main(void)
{
    int arr[3][4];

    // &arr[0][0] 表示数组首成员的地址
    printf("&arr[0][0] = %p\n", &arr[0][0]);

    // &arr[0] 表示数组首行的地址
    printf("&arr[0] = %p\n", &arr[0]);

    // arr[0] 表示数组首行首成员的地址
    printf("arr[0] = %p\n", arr[0]);

    // arr 表示数组首行的地址
    printf("arr = %p\n", arr);

    // *arr 表示数组首行首成员的地址
    printf("*arr = %p\n", *arr);

    // &arr 表示整个数组的地址
    printf("&arr = %p\n", &arr);

    printf("-------------------------------\n");
    printf("&arr[0][0] + 1 = %p\n", &arr[0][0] + 1);
    printf("&arr[0] + 1 = %p\n", &arr[0] + 1);
    printf("arr[0] + 1 = %p\n", arr[0] + 1);
    printf("arr + 1 = %p\n", arr + 1);
    printf("*arr + 1 = %p\n", *arr + 1);
    printf("&arr + 1 = %p\n", &arr + 1);

    return 0;
}
/*
    &arr[0][0] = 0x7fffffffe8c0
    &arr[0] = 0x7fffffffe8c0
    arr[0] = 0x7fffffffe8c0
    arr = 0x7fffffffe8c0
    *arr = 0x7fffffffe8c0
    &arr = 0x7fffffffe8c0
    -------------------------------
    &arr[0][0] + 1 = 0x7fffffffe8c4
    &arr[0] + 1 = 0x7fffffffe8d0
    arr[0] + 1 = 0x7fffffffe8c4
    arr + 1 = 0x7fffffffe8d0
    *arr + 1 = 0x7fffffffe8c4
    &arr + 1 = 0x7fffffffe8f0
*/
```



#### [4]  二维数组和指针产生的关系

二维数组并不能直接和二级指针或一级指针产生关系

只有相应类型的数组指针才能和二维数组产生关系

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int arr[3][4];
    int *p;
    int **pp;

    p = arr;   // 错误：类型不匹配
    pp = arr;  // 错误：类型不匹配

    int (*p1)[4] = arr;  // 指向包含 4 个 int 数组的指针

    // 二级指针的正确用法（模拟二维数组）
    int **pp = malloc(3 * sizeof(int *));  // 分配指针数组
    for (int i = 0; i < 3; i++)
    {
        pp[i] = malloc(4 * sizeof(int));  // 每个指针指向一个int数组
    }

    return 0;
}
/*
    int arr[3][4]; -> arr 的类型是 int (*)[4] 指向包含 4 个 int 类型数组的指针
    不是 int * (指向 int 的指针)
    也不是 int** (指向 int 指针的指针)
*/
```



## 5.  二维数组的初始化

`数据类型 数组名[行数][列数] = {{数值, 数值}, {数值, 数值} ...}`

```c
int arr[2][3] = {{1, 2, 3}, {4, 5, 6}};
int arr[2][3] = {11, 22, 33, 44, 55};  
/* 	打印
    11 22 33
    44 55 0
*/
int arr[2][3] = {0};
int arr[][3] = {11, 22, 33, 44, 55};  // 二维数组在初始化的时候可以省略行数, 但是不能省略列数
```



## 6.  二维数组和函数

```c
#include <stdio.h>

void print(const int p[3][4], int hang, int lie)
{
    int i = 0, j = 0;

    for(i = 0; i < hang; i++)
    {
        for(j = 0; j < lie; j++)
        {
            printf("p[%d][%d] = %d\n", i, j, p[i][j]);
        }
    }
}

void change(int p[][4], int hang, int lie)
{
    int i = 0, j = 0;

    for(i = 0; i < hang; i++)
    {
        for(j = 0; j < lie; j++)
        {
            scanf("%d", &p[i][j]);
        }
    }
}

int main(void)
{
    int arr[3][4] = {1,2,3,4,5,6,7,8,9,10,11,12};
    int hang = sizeof(arr) / sizeof(arr[0]);
    int lie = sizeof(arr[0]) / sizeof(arr[0][0]);

    print(arr, hang, lie);  // 通过print()打印arr数组中的数据

    change(arr, hang, lie);  // 通过change()修改arr数组中的数据

    print(arr, hang, lie);  // 通过print()打印arr数组中的数据

    return 0;
}
```



## 7.  多维数组

```c
/*
    俄罗斯方块
*/

#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>

int main(void)
{
    // 4*4 组成图形, 4 种状态, 7 种图形
    int arr[7][4][4][4] = {
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,0,0},
                                {1,1,1,1}
                            },
                            {
                                {0,0,0,1},
                                {0,0,0,1},
                                {0,0,0,1},
                                {0,0,0,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,0,0},
                                {1,1,1,1}
                            },
                            {
                                {0,0,0,1},
                                {0,0,0,1},
                                {0,0,0,1},
                                {0,0,0,1}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,0,0},
                                {0,1,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,1,0},
                                {0,0,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,1,1},
                                {0,0,0,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,1},
                                {0,0,0,1},
                                {0,0,1,1}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,0},
                                {0,1,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,0},
                                {0,0,1,1},
                                {0,0,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,1,1},
                                {0,0,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,1},
                                {0,0,1,1},
                                {0,0,0,1}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,0,1},
                                {0,1,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,0},
                                {0,0,1,0},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,1,1},
                                {0,1,0,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,0,1},
                                {0,0,0,1}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,1,0},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,1},
                                {0,0,1,1},
                                {0,0,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,1,1,0},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,1},
                                {0,0,1,1},
                                {0,0,1,0}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,1,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,0,1,1}
                            }
                        },
                        {
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,1,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,0},
                                {0,0,1,1},
                                {0,0,0,1}
                            },
                            {
                                {0,0,0,0},
                                {0,0,0,0},
                                {0,0,1,1},
                                {0,1,1,0}
                            },
                            {
                                {0,0,0,0},
                                {0,0,1,0},
                                {0,0,1,1},
                                {0,0,0,1}
                            }
                        }
    };

    int a = 0, b = 0, i = 0, j = 0;

    srand(getpid());

    while (1)
    {
        a = rand() % 7;  // 7 种图形随机出现
        b = rand() % 4;  // 4 种状态随机出现
        system("clear");  // 清屏
        for (i = 0; i < 4; i++)
        {
            for (j = 0; j < 4; j++)
            {
                if (arr[a][b][i][j] == 1)
                    printf("[]");
                else
                    printf("  ");
            }
            printf("\n");
        }
        sleep(1);  // 休眠 1 s
    }

    return 0;
}
```

# 十七.  排序算法

## 1.  冒泡排序

- 从第一个元素开始，相邻两个元素比较
- 大的往后移（就像大泡泡往上冒）
- 这样每一轮都会把当前最大的数 "冒" 到最后面
- 每轮可能多次交换

```c
/*
	冒泡排序
	录入 10 个数, 从小到大排序
*/
#include <stdio.h>

#define ARR_LENGTH 10

void init_arr(int *arr, int size);  // 初始化数组
void sort(int *arr, int size);  // 排序
void print_arr(int *arr, int size);

int main(void) 
{
	int arr[ARR_LENGTH] = { 0 };

	init_arr(arr, ARR_LENGTH);
	
	sort(arr, ARR_LENGTH);

	print_arr(arr, ARR_LENGTH);
}

void init_arr(int *arr, int size)
{
	printf("录入 10 个数 :\n");
	for (int i = 0; i < size; i++)
	{
		scanf("%d", arr + i);
	}
}

void sort(int *arr, int size) 
{
	// 轮数, n 个数需要 n-1 轮 (因为最后一轮只剩 1 个数，不用比了)
	for (int i = 0; i < size - 1; i++)
	{
		// 每轮比较的次数
		// 第 1 轮  ->  比较 n-1-0 次
		// 第 2 轮  ->  比较 n-1-1 次
		// 第 i 轮  ->  比较 n-1-i 次
		for (int j = 0; j < size - 1 - i; j++ )
		{
			if (arr[j] > arr[j + 1]) {
				int temp = arr[j];
				arr[j] = arr[j + 1];
				arr[j + 1] = temp;
			}	
		}
	}
}

void print_arr(int *arr, int size)
{
	printf("排序后 :\n");
	for (int i = 0; i < size; i++)
	{
		printf("%d ", arr[i]);
	}
}
```



## 2.  选择排序

- 先找出最小的, 然后放到最左边
- 然后在剩下的数中再找出最小的, 放到左边第二个位置
- 重复过程直到排好
- 每轮最多一次交换

```c
/*
	选择排序
	录入 10 个数, 从小到大排序
*/
#include <stdio.h>

#define ARR_LENGTH 10

void init_arr(int *arr, int size);  // 初始化数组
void sort(int *arr, int size);  // 排序
void print_arr(int *arr, int size);

int main(void)
{
	int arr[ARR_LENGTH] = { 0 };

	init_arr(arr, ARR_LENGTH);

	sort(arr, ARR_LENGTH);

	print_arr(arr, ARR_LENGTH);
}

void init_arr(int *arr, int size)
{
	printf("录入 10 个数 :\n");
	for (int i = 0; i < size; i++)
	{
		scanf("%d", arr + i);
	}
}

void sort(int *arr, int size)
{
	// 轮数, n 个数需要 n-1 轮 (因为最后一轮只剩 1 个数，不用比了)
	for (int i = 0; i < size - 1; i++)
	{
		// 1. 假设当前元素是最小的
		int min_index = i;

		// 2. 在剩下的元素中找出真正的最小值
		for (int j = i + 1; j < size; j++)
		{
			if (arr[j] < arr[min_index])
			{
				min_index = j;  // 更新最小值的索引
			}
		}

		// 3. 如果找到了更小的值, 交换
		if (min_index != i)
		{
			int temp = arr[i];
			arr[i] = arr[min_index];
			arr[min_index] = temp;
		}
	}
}

void print_arr(int *arr, int size)
{
	printf("排序后 :\n");
	for (int i = 0; i < size; i++)
	{
		printf("%d ", arr[i]);
	}
}
```



## 3.  快速排序

# 十八.  字符数组和字符指针

## 1.  字符数组

在 C 语言中有字符串, 但是没有字符串类型

如果想存储字符串, 可以使用字符串数组存储字符串



#### [1]  循环录入字符数据时 :

- `scanf("%d", arr + i);`   编译报警告类型不匹配, 执行报核心已转储
- `scanf("%hhd", arr + i);`  注意 char 是 1 字节, 所以用 %hhd
- `scanf("%c", brr + i);`   录入字符格式的数据时, 空格符, 换行符也算录入的字符, 会存到数组中

```c
/*
	字符数组
*/
#include <stdio.h>

void print(char *p, int size);

int main(void)
{
	char arr[5];
	char brr[5];

	printf("输入 5 个数字:\n");
	for (int i = 0; i < 5; i++)
	{
		// 注意 char 是 1 字节, 所以用 %hhd
		scanf("%hhd", arr + i);
		// 编译报警告类型不匹配, 执行报核心已转储
		//scanf("%d", arr + i);
	}

	printf("打印 arr 字符数组:\n");
	print(arr, 5);

	printf("=========================\n");

	printf("输入 5 个字母:\n");
	for (int i = 0; i < 5; i++)
	{
		// 录入字符格式的数据时, 空格符, 换行符也算录入的字符, 会存到数组中
		scanf("%c", brr + i);
	}
	printf("打印 brr 字符数组:\n");
	print(brr, 5);

	return 0;
}

void print(char *p, int size)
{
	for (int i = 0; i < size; i++)
	{
		printf("p[%d] = %d\n", i, p[i]);
	}

}
/*
	1 2 3 4 5
	打印 arr 字符数组:
	p[0] = 1
	p[1] = 2
	p[2] = 3
	p[3] = 4
	p[4] = 5
	=========================
	输入 5 个字母:
	a b c d e
	打印 brr 字符数组:
	p[0] = 10  ->  输入完 5 后按回车的回车符 '\n'  
	p[1] = 97  ->  a 的 ASCII 码
	p[2] = 32  ->  空格符 " " 的 ASCII 码
	p[3] = 98  ->  b 的 ASCII 码
	p[4] = 32  ->  空格符 " " 的 ASCII 码

	输入 5 个数字:
	1 2 3 4 5
	打印 arr 字符数组:
	p[0] = 1
	p[1] = 2
	p[2] = 3
	p[3] = 4
	p[4] = 5
	=========================
	输入 5 个字母:
	abcdefghijklmopqrstuvwxyz   ->  只会读取数组最大长度的字符, 不会造成数组越界
	打印 brr 字符数组:
	p[0] = 10  ->  输入完 5 后按回车的回车符 '\n' 
	p[1] = 97
	p[2] = 98
	p[3] = 99
	p[4] = 100
*/
```



#### [2]  使用 `scanf("%s", arr);`  录入字符串, 读取每个字符到数组中

- 读取时遇到空白符 (空格 Tab 换行符) 就会被截断
- 跳过前面的空白符, 从第一个非空白字符开始读取
- 读取的字符串长度 ( 不算 '\0' ) 超过数组长度时, 造成数组越界

```c
/*
	字符数组
*/
#include <stdio.h>

void print(char *p, int size);

int main(void)
{
	char arr[5];

	printf("输入一个字符串:\n");

	// 录入字符串, 读取单个字符存到数组中
	scanf("%s", arr);  // arr 数组首成员的地址

	printf("打印 arr 字符数组:\n");
	print(arr, 5);

	return 0;
}

void print(char *p, int size)
{
	for (int i = 0; i < size; i++)
	{
		printf("p[%d] = %d\n", i, p[i]);
	}

}
/*
	输入一个字符串:
	abc de                ->  遇到空白符 (空格 Tab 换行符) 就会被截断
	打印 arr 字符数组:
	p[0] = 97
	p[1] = 98
	p[2] = 99
	p[3] = 0
	p[4] = 0

	输入一个字符串:
		abc               ->  跳过前面的空白符, 从第一个非空白字符开始读取
	打印 arr 字符数组:
	p[0] = 97
	p[1] = 98
	p[2] = 99
	p[3] = 0
	p[4] = 0

	输入一个字符串:
	abcdefghijklmnopqrstuvwxyz   ->  字符数组会把这 26 个字符存到数组中, 造成数组越界
	打印 arr 字符数组:
	p[0] = 97
	p[1] = 98
	p[2] = 99
	p[3] = 100
	p[4] = 101
	*** stack smashing detected ***: terminated
*/
```



#### [3]  字符数组初始化

```c
#include <stdio.h>

int main(void)
{
    char arr[10] = {11,22,33,44,55,66,77,88,99,100};  // ✔️
    char brr[10] = {0};  // ✔️ 所有成员初始化为 0
    char crr[10] = {'0'};  // ✔️  等价于 char crr[10] = {48};
    char drr[10] = {'\0'};  // ✔️  等价于 char crr[10] = {0};
    char err[10] = {'a', 'b', 'c', 'd'};  // ✔️
    char frr[10] = "hello!";  // ✔️ 把字符串中每一个字符存储到字符数组中
    
    char arr[10];
    arr = "abcde";  // ❌ 数组名不能参与赋值运算, 数组名是一个指针常量
    
    return 0;
}   
```



## 2.  字符指针

字符数组  `char arr[10] = "hello";`

- 存储字符串中的每个字符 `('h' 'e' 'l' 'l' 'o' '\0' '0' '0' '0'....)`
- 数组名是指针常量, 不能做赋值运算

字符指针  `const char *str = "world";`

- `str` 是一个指针, 存储的是字符串常量(`read only`)的首地址
- `str` 指向字符串常量区, 只读不能修改, 不能做赋值运算
  - `str = "narcissus";`   ✔️  str 是一个指针, 指向了一个新的字符串常量
  - `str[1] = '$';`   ❌ str 指向字符串常量区, 不能修改, 不能做赋值运算

```c
#include <stdio.h>

int main(void)
{
    char arr[10] = "hello";  // 存储字符串中的每个字符 ('h' 'e' 'l' 'l' 'o' '\0' '0' '0' '0'....)
    //char *str = "world";
    const char *str = "world";  // str 是一个指针, 存储的是字符串常量(read only)的首地址

    printf("arr = %s\n", arr);  // arr = hello
    printf("str = %s\n", str);  // str = world

    scanf("%s", arr);  // ✔️  录入数组成员的值
    scanf("%s", str);  // ❌ str 指向字符串常量区, 只读不能修改

    //arr = "narcissus";  // ❌ 数组名是指针常量, 不能做赋值运算
    str = "narcissus";  // ✔️  str 是一个指针, 指向了一个新的字符串常量

    printf("str = %s\n", str);  // str = narcissus


    arr[1] = '$';  //  ✔️ 修改数组成员的值
    //str[1] = '$';  // ❌ str 指向字符串常量区, 不能修改, 不能做赋值运算

    return 0;
}
```



## 3.  string 函数的使用

#### 1.  `strcpy()`  复制字符串

`strcpy()` 和 `strncpy()`  函数返回一个指向目标字符串 dest 的指针

```c
// 将 src 字符串复制到 dest（包括 '\0'）
char *strcpy(char *dest, const char *src);

/* 
	最多复制 n 个字符到 dest
	如果 src长度 ≥ n，不会自动添加 '\0' ！
	如果 src长度 < n，会用\0填充剩余部分
*/
char *strncpy(char *dest, const char *src, size_t n);
// 用后手动添加 '\0'
strncpy(dest, "hello", 5);
dest[5] = '\0';
```

```c
/*
	字符串函数
	strcpy  复制字符串
*/
#include <stdio.h>
#include <string.h>

int main(void)
{
    char dest[10] = "Hello";
    char *src = "World";

    // strcpy(dest, src) 函数返回的指针就是 dest, 所以这俩的值相同
    printf("strcpy = %s\n", strcpy(dest, src));  // strcpy = World
    printf("dest = %s\n", dest);  // dest = World

    //strcpy(src, dest);  // 不可以, 因为 src 指向常量区

    printf("strcpy = %s\n", strcpy(dest, "Easthome"));  // strcpy = Easthome
    printf("dest = %s\n", dest);  // dest = Easthome

    //char test[10] = "abcde";
    ////strcpy(dest, test);
    ////第一个参数必须是字符数组,第二个参数可以是任意形式的字符串
    //printf("strcpy = %s\n", strcpy(dest, src));

    //printf("dest = %s\n", dest);

    return 0;
}
```

`mystrcpy()`

```c
/*
	字符串函数
	strcpy  复制字符串
*/
#include <stdio.h>
#include <string.h>

char *mystrcpy1(char *dest, const char *src);
char *mystrcpy2(char *dest, const char *src);

int main(void)
{
	const char *src = "hello";
	char dest[10] = "world";

	printf("strcpy = %s\n", mystrcpy2(dest, src));  // strcpy = hello
	printf("dest = %s\n", dest);  // dest = hello

	return 0;
}

char *mystrcpy2(char *dest, const char *src)
{
	char *save = dest;  // 保存 dest 的原始地址

	while (*dest++ = *src++);

	return save;
}

char *mystrcpy1(char *dest, const char *src)
{
	int i = 0;

	for (i = 0; src[i] != '\0'; i++)
	{
		dest[i] = src[i];  // 拷贝有效字符
	}
	dest[i] = '\0'; // 手动添加尾零

	return dest;
}
```



#### 2.  `strcat()`   拼接字符串

`strcat()` 和 `strncat()`  函数返回一个指向目标字符串 dest 的指针

```c
// 将 src 字符串拼接到 dest 后面, 覆盖掉 dest 的 '\0'
char *strcat(char *dest, const char *src);

// 最多拼接 n 个字符到 dest 末尾
char *strncat(char *dest, const char *src, size_t n);

char dest[20] = "hello";
strncat(dest, " world!!!", 6);  // 只拼接" world"
// 结果: "hello world"
```

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char dest[10] = "Hello";
    const char *src = "World";

    // strcat() 函数返回一个指向目标字符串 dest 的指针
    // 将 src 字符串拼接到 dest 后面, 覆盖掉 dest 的 '\0'
    printf("strcat(dest, src) = %s\n",strcat(dest, src));  // strcat(dest, src) = HelloWorld
    printf("dest = %s\n", dest);  // dest = HelloWorld
   
    return 0;
}
```

`mystrcat()`

```c
#include <stdio.h>
#include <string.h>

char *mystrcat(char *dest, const char *src);

int main(void)
{
    char dest[10] = "Hello";
    const char *src = "World";

    // 将 src 字符串拼接到 dest 后面, 覆盖掉 dest 的 '\0'
    printf("strcat(dest, src) = %s\n", mystrcat(dest, src));  // mystrcat(dest, src) = HelloWorld
    printf("dest = %s\n", dest);  // dest = HelloWorld

    return 0;
}

char *mystrcat(char *dest, const char *src) 
{
    int i = 0, j = 0;  // 循环变量

    for (i = 0; dest[i] != '\0'; i++);  // 找出 dest '\0' 的位置
   
    for (j = 0; src[j] != '\0'; j++)
    {
        dest[i + j] = src[j];  // 拼接有效字符串
    }
    dest[i + j] = src[j];  // 拼接 '\0'

    return dest;
}
```



#### 3.  `strcmp()`   比较字符串内容

按字典顺序比较两个字符串, 从第一个字符开始, 逐个字符比较他们的 `ASCII` 值

- 如果 `s1 = s2` 则返回 0
- 如果 `s1 > s2` 则返回 正
- 如果 `s1 < s2` 则返回 负

```c
// 比较字符串长度, 返回一个整数
int strcmp(const char *s1, const char *s2);
// 比较字符串前 n 个字符
int strncmp(const char *s1, const char *s2, size_t n);
```

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char dest[10] = "Hello";
    const char *src = "World";

    // dest 的第一个字符是 'H'  ASCII值是 72
    // src  的第一个字符是 'W'  ASCII值是 87
    // 'H' - 'W' = 72 - 87 = -15
    printf("strcat(dest, src) = %d\n", strcmp(dest, src));  // strcat(dest, src) = -15

    dest[0] = 'W';  // 第一个字符换成相同的 'W'
    // 第一个字符相同, 开始比较第二个字符
    // 'e' - 'o' = 101 - 111 = -10
    printf("strcat(dest, src) = %d\n", strcmp(dest, src));  // strcat(dest, src) = -10

    dest[0] = 'H';  // 换回来
    src = "Hello";  // 让 src 指向一个新的字符串, 和 dest 的字符串内容相同
    // 逐个字符比较, 全部相同返回 0
    printf("strcat(dest, src) = %d\n", strcmp(dest, src));  // strcat(dest, src) = 0

    return 0;
}
```

`mystrcmp()`

```c
#include <stdio.h>
#include <string.h>

int mystrcmp(const char *s1, const char *s2);

int main(void)
{
    char dest[10] = "Hello";
    const char *src = "World";

    // dest 的第一个字符是 'H'  ASCII值是 72
    // src  的第一个字符是 'W'  ASCII值是 87
    // 'H' - 'W' = 72 - 87 = -15
    printf("strcat(dest, src) = %d\n", mystrcmp(dest, src));  // strcat(dest, src) = -15

    dest[0] = 'W';  // 第一个字符换成相同的 'W'
    // 第一个字符相同, 开始比较第二个字符
    // 'e' - 'o' = 101 - 111 = -10
    printf("strcat(dest, src) = %d\n", mystrcmp(dest, src));  // strcat(dest, src) = -10

    dest[0] = 'H';  // 换回来
    src = "Hello";  // 让 src 指向一个新的字符串, 和 dest 的字符串内容相同
    // 逐个字符比较, 全部相同返回 0
    printf("strcat(dest, src) = %d\n", mystrcmp(dest, src));  // strcat(dest, src) = 0

    return 0;
}

int mystrcmp(const char *s1, const char *s2)
{
    int i = 0;
    for (i = 0; s1[i] == s2[i] && s1[i] != '\0'; i++);
    return s1[i] - s2[i];
}
```



#### 4.  `strlen()`   获取字符串长度 (不包括 `'\0'`)

```c
// 返回字符串长度 (不包括 '\0')
size_t strlen(const char *s);
// 在 maxlen 范围内查找 '\0', 避免读越界
size_t strnlen(const char *s, size_t maxlen);
```

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char dest[10] = " Hello ";  // 开头结尾都有一个空格
    const char *src = "Wo rld";  // 中间有一个空格

    printf("dest = %d\n", strlen(dest));  // dest = 7
    printf("src = %d\n", strlen(src));  // src = 6 

    return 0;
}
```

`mystrlen()`

```c
/*
    mystrlen  获取字符串长度 (不包括 '\0')
*/
#include <stdio.h>
#include <string.h>

size_t mystrlen1(const char* str);
size_t mystrlen2(const char *str);

int main(void)
{
    char dest[10] = " Hello ";  // 开头结尾都有一个空格
    const char *src = "Wo rld";  // 中间有一个空格

    printf("dest = %d\n", mystrlen2(dest));  // dest = 7
    printf("src = %d\n", mystrlen2(src));  // src = 6 

    return 0;
}

size_t mystrlen2(const char *str)
{
    const char *save = str;
    while (*++str);
    return save - str;
}

size_t mystrlen1(const char *str)
{
    int i = 0;
    for (i = 0; str[i] != '\0'; i++);
    return i;
}
```



#### 5.  `strchr`  查找字符第一次出现

```c
// 查找字符 c 在 s 中第一次出现的位置, 找到返回指针, 没找到返回 NULL
char *strchr(const char *s, int c);
// 查找字符 c 在 s 中最后一次出现的位置
char *strrchr(const char *s, int c);

// 示例： 找文件扩展名
char *filename = "document.backup.txt";
char *dot = strrchr(filename, '.');
if (dot) {
    printf("扩展名: %s\n", dot + 1);  // "txt"
}
```



#### 6.  `strstr`   查找子串

```c
// 在 haystack 中查找 needle 子串
char *strstr(const char *haystack, const char *needle);
// 示例：
char *text = "The quick brown fox jumps over the lazy dog";
char *found = strstr(text, "fox");
if (found) {
    printf("text = %p\n", text);
	printf("found = %p\n", found );
    printf("找到'fox'在位置: %ld\n", found - text);
}
/*
     text = 0x555555556008
    found = 0x555555556018
    找到'fox'在位置: 16
*/
```



#### 7.  `strtok()`   分割字符串

```c
//  用分隔符分割字符串, 修改原字符串将分隔符替换为 '\0'
char *strtok(char *str, const char *delim);
// 示例：
char str[] = "apple,banana,orange";
char *token = strtok(str, ",");
// 第一次调用：传入要分割的字符串和分隔符","
// strtok 会：
// 1. 找到第一个','，把它替换为'\0'
// 2. 返回指向 "apple" 开头的指针, 即 token
// 3. strtok 内部保存下一个开始位置（指向'banana'的'b'）
while (token)   // 只要 token 不是 NULL 就继续循环
{
    printf("token: %s\n", token);
    token = strtok(NULL, ",");
    // 后续调用：第一个参数传 NULL
    // strtok 会：
    // 1. 使用内部保存的位置继续
    // 2. 找到下一个','，替换为'\0'
    // 3. 返回指向 "banana" 开头的指针, 即 token
    // 4. strtok 内部保存下一个开始位置（指向'orange'的'o'）
    // 5. 如果没有更多 token，返回 NULL
}
// 结果: apple, banana, orange
```



#### 8.  `strsep()`   分割字符串

```c
// 用分隔符分割字符串
char *strsep(char **stringp, const char *delim);
// 示例：
// // 在 Linux 上，使用 strsep 需要在文件开头定义
#define _GNU_SOURCE    // 或 #define _BSD_SOURCE
#include <stdio.h>
#include <string.h>
int main(void){
    char str[] = "one,,two,three";
    char *p = str;
    char *token;
    while ((token = strsep(&p, ",")) != NULL) {
        if (*token != '\0') {  // 跳过空token
            printf("'%s'\n", token);
        }
    }
}
// 结果: 'one', 'two', 'three'
```



`strsep()` 和 `strtok()` 的区别

```c
char str[] = "apple,banana,,orange";

/*
使用 strtok:
      'apple'
      'banana'
      'orange'
      
使用 strsep:      
      'apple'
      'banana'
      ''           <-- 保留了空字段！
      'orange'
*/
```



#### [9]  `strspn() 和 strcspn()`  获取前缀子字符串的长度

```c
// 计算字符串开头连续包含在指定字符集中的字符数量
size_t strspn(const char *s, const char *accept);
// 计算字符串开头连续不包含在指定字符集中的字符数量
size_t strcspn(const char *s, const char *reject);

// 示例:
char str[] = "123abc456";
    
// strspn: 计算开头连续包含的个数
size_t len1 = strspn(str, "0123456789");
printf("%d\n", len1);  // 3  (因为"123"都是数字，遇到 'a' 停止)

// strcspn: 计算开头连续不包含的个数
size_t len2 = strcspn(str, "abcdefghijklmnopqrstuvwxyz");
printf("%d\n", len2);  // 3 (因为"123"都不是字母，遇到'a'停止)

// 实际应用：跳过字符串开头的空格
char text[] = "   Hello World";
size_t skip = strspn(text, " \t\n\r");
printf("跳过%zu个空白后的文本: \"%s\"\n", skip, text + skip);
// 输出: 跳过3个空白后的文本: "Hello World"
```

