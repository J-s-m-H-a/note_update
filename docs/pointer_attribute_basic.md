# 所有不懂的知识集合

左值引用、右值引用、延长生命周期、纯右值、将亡值、临时对象、左值绑定一切、std::move()函数

端口转发、完美转发、类型转换、模板、引用折叠、noexcept、constexpr

# 指针与引用(基础版)

## 指针(基础)

### 指针包含3要素：<span style="color:red">内存地址、数据大小、解读方式</span>

1. 内存地址：计算机系统将物理内存空间抽象成为一个很长的数组，由于本机处理器intel Core i9是64位处理器，以8字节地址存储指针类型的变量，即物理内存空间为`0x0000000000000000~0xFFFFFFFFFFFFFFFF`，但是并不是所有的地址都是可用的，地址空间从低到高依次为

```
代码区->堆结构(从下往上增长)->外来库->
栈结构
(从上往下增长，intel处理器(CISA)中栈最下层为影空间，
(RISA)采用红区机制，红区在栈下方)
->核空间(kernel)
```

<div style="background: #c4f5d26c; padding: 15px; border-radius: 8px; border: 1px solid #A5D6A7;">
    ✅ <strong>补充</strong>：

- 一般我们能操作的指针存储的位置是**栈和堆**，核空间的访问交给操作系统

- 1 byte = 8 bit, 将位用16进制表示，2个字符(C5) = 1个字节(1100 0101)

- 而上面说的8字节地址，就需要用16个字符表示

- 一般高级语言能够修改的数据最少为1个字节，毕竟一个字节内部的位没有直接读取的方式，**寄存器**会直接找到地址对应的位，按照寄存器的类型(64/32/16/8)读取
</div>



2. 数据大小(字节数)：以`int16(short)`类型为例，数据大小16bit = 2byte，**另外**，现在的大多数操作系统都按照**小端法**存储数据(低位低地址)，比如`short a = 0x1234`在内存地址中存储为

```cpp
以0x100为地址开头举例
short a = 3106; // (0x0C22)
0x101 : 0b00001100;
0x100 : 0b00100010; // 低位:34 低地址:0x100
```

3. 读取方式：

```cpp
short pa* = a;
*((char*) a); // 指定读取方式
*a; // 默认读取方式
```
注意(char*) a得到的结果是临时对象，先解引用，后到分号生命周期结束

<div style="border-left: 6px solid #FF6B6B; background: #FFF5F5; padding: 12px 20px; border-radius: 6px; margin: 16px 0;" markdown="1">
  <strong>⚠️ 指针T*读取类型的结果是T &：</strong> 得到指向对象的一个引用，下面会细讲
  
  **例**：如果T是`int`，得到结果为`int &`，左值引用类型
</div>

### 指针的基础运算

<div style="background: #c4f5d26c; padding: 15px; border-radius: 8px; border: 1px solid #A5D6A7;">
    ✅ <strong>指针运算，记指针类型为T *</strong>：

1. 解指针`*p`，得到`T &`类型，即得到的是指向对象的一个副本[(引用)]()
2. 指针偏移`p+1`，得到`T*`类型，得到指向现有指针正偏移`sizeof(T)`(地址向高)的指针
- 语法糖`a[b] <==> *(a + b)`，像汇编语言的基偏寻址
- 可以写为`p[1]`，也可以负偏移`p[-1]`，当然可以`0[p]`(有病 ε=( o｀ω′)ノ )
3. 指针求差`p1-p2`，得到`ptrdiff_t`，整数类型，偏移量
</div>

### 指针常量 & 常量指针

<div style="border-left: 6px solid #FF6B6B; background: #FFF5F5; padding: 12px 20px; border-radius: 6px; margin: 16px 0;" markdown="1">
  <strong>⚠️ 辨析：</strong> 关键在于*号的位置
  
  指针常量：指向变量的指针，这个指针是常量，即其存储的地址不会改变，解读的类型不会变
  常量指针：指针是变量，可以更改指向的元素，但是指针只能指向常量
</div>

```cpp
int* const pc;
const int* cp; // 等价于int const* cp
```
详细见[const修饰符]()

### 指针与数组

```cpp
<T> name[count]
int arr[5]; 
```

以T类型为元素类型，找count*sizeof(T)大小的连续内存空间，构成的新对象，叫做数组。

用数组名代指数组类型的对象，并把这个对象的地址绑定到到数组名，

**数组名不是`T*`类型的对象**，而是`int[count]`，其含义是

c++机制下**指向数组的指针**可以退化为`T*`，首元素的指针类型，因而有时数组名被误认为`T*`类型

<span style="color:red;">验证上述内容可以通过`sizeof()`函数的<span style="font-weight:bold">不退化</span>的特性</span>

```cpp
int arr[5] = {0};
std::cout << typeid(arr).typename() << std::endl;
std::cout << typeid(int(*)[5]).typename() << std::endl; // 用这种方式确定数组名的真正含义 
std::cout << decltype(arr) << std::endl; // c++11标准下获取的方法
std::cout << typeof(arr) << std::endl;   // c++23标准下获取的方法
std::cout << sizeof(arr) << std::endl; // 返回5*sizeof(int)
std::cout << sizeof(&(*arr)) << std::endl; // 返回sizeof(int*)
```

特别的，如果T类型为**数组类型**，那么可以构建一个以数组为元素的数组，就是所谓的**二维数组**

```cpp
int arr[2][5] = {0};
// 这里的arr是数组名，代表以int[5]数组为元素的数组，其元素个数为2，每个元素大小为5*sizeof(int)
```

### 数组指针(基础)

复杂的放到泛型指针里讲

对数组对象取地址，可以得到类型为`int(*)[count]`的对象，这种对象称之为**数组指针**

```cpp
int arr[2] = {0};
int *parr = &arr;
std::cout << typeid(parr).typename() << std::endl;
```

<div style="border-left: 6px solid #FF6B6B; background: #FFF5F5; padding: 12px 20px; border-radius: 6px; margin: 16px 0;" markdown="1">
  <strong>⚠️ 指针数组 & 数组指针：</strong> 本质不同，理论上不会混
  
  - 指针数组 = 以指针类型为元素的**数组**，本质是数组，元素是指针
  - 数组指针 = 指向数组类型的**指针**，本质是指针，指向数组对象

  ⚠️注意，**数组指针**偏移1，会直接跨过整个数组(<span style="color:red">一定要是数组指针!</span>)

</div>

## 引用(基础)

### 程序设计的两个维度：语义和实现

- **语义**：从**程序语言设计**的角度考虑，被**设计**出来用于达成某种目的
- **实现**：从**编译器**的角度考虑，这种*设计*如何**被编译器解释、如何执行**

### 引用是什么

- **语义**：变量的**替身**，操作引用=操作原变量
- **实现**：定义一个新的**常量**(指针常量)，保存所引用变量的**地址**，操作引用相当于解指针

### 引用的目的--引用传递语义

从函数的变量作用域出发分析

<div style="background: #ebf8d1cc; border: 1px solid #ebf8d1cc; border-radius: 6px;">
  <span style="color: blue; font-size: 15pt; font-weight: bold;">一般的函数参数传递通过值传递：</span>
  <div style="display: flex; gap: 20px;">
    <div style="flex: 1; background: #d7e2ff; padding: 12px; border-radius: 8px;">
      <b>传入构造</b><br>函数单独开辟一片命名空间，将参数名存好，然后调用类型的复制构造函数，将外部的值拷贝到这个命名空间
    </div>
    <div style="flex: 1; background: #c3fef4; padding: 12px; border-radius: 8px;">
      <b>修改</b><br>此时函数对变量的修改都在命名空间以内，对外部变量本身没有影响
    </div>
    <div style="flex: 1; background: #fee3c3de; padding: 12px; border-radius: 8px;">
      <b>返回析构</b><br>当函数返回时，函数命名空间内的所有变量生命周期结束，析构+内存释放(弹栈)
    </div>
  </div>
</div>

<br>

换成引用后

<br>

<div style="background: #ebf8d1cc; border: 1px solid #ebf8d1cc; border-radius: 6px;">
  <span style="color: blue; font-size: 15pt; font-weight: bold;">函数参数的引用传递：</span>
  <div style="display: flex; gap: 20px;">
    <div style="flex: 1; background: #d7e2ff; padding: 12px; border-radius: 8px;">
      <b>传入构造</b><br>函数单独开辟一片命名空间，将参数名存好，然后调用类型的复制构造函数，将参数的地址传过去(编译器层面)
    </div>
    <div style="flex: 1; background: #c3fef4; padding: 12px; border-radius: 8px;">
      <b>修改</b><br>此时函数对变量的修改都在命名空间以内，但是修改引用参数时，相当于通过解指针修改，因此访问和外部变量相同的内存
    </div>
    <div style="flex: 1; background: #fee3c3de; padding: 12px; border-radius: 8px;">
      <b>返回析构</b><br>当函数返回时，函数命名空间内的所有变量生命周期结束，析构+内存释放(弹栈)
    </div>
  </div>
</div>

<br>

**引用传递**
- **语义**：传递变量本身，而不是变量的值
- **实现**：**函数栈只能进行**值传递，将外部参数的地址值传入函数内部，再通过解指针的方式操纵外部数据