#### static作用

1. 用于函数内部修饰变量，即函数内的静态变量。这种变量的生存期长于该函数，使得函数具有一定的“状态”。使用静态变量的函数一般是不可重入的，也不是线程安全的。
2. 用在文件级别（函数体之外），修饰变量或函数，表示该变量或函数只在本文件(tu)可见，其他文件(tu)看不到也访问不到该变量或函数。专业的说法叫“具有 internal linkage”（简言之：不暴露给别的 translation unit）。
3. 用于修饰 class 的数据成员，即所谓“静态成员”。这种数据成员的生存期大于class 的对象（实体 instance）。静态数据成员是每个 class 有一份，普通数据成员是每个 instance 有一份，因此也分别叫做 class variable 和 instance variable。
4. 用于修饰 class 的成员函数，即所谓“静态成员函数”。这种成员函数只能访问class variable 和其他静态程序函数，不能访问 instance variable 或 instance method。

#### extern作用

1. 用在symbol之前（函数和变量），声明存在这个变量，但可能不在当前的编译单元内，提示编译器到其他的TU内找。

2. extern “c”进行链接指定，说明声明的symbol具有C-linkage，使用C语言的name mangling来查找symbol

#### volatile作用

1. volatile保证每次对变量的访问都是访问内存，并且访问volatile之间的顺序是不会被优化改变(单线程，多线程下不保证)。c/ c++中的volatile应只用于外设驱动程序

2. volatile 不能解决多线程中的问题。按照 Hans Boehm & Nick Maclaren 的总结，volatile 只在三种场合下是合适的。和信号处理（signal handler）相关的场合；和内存映射硬件（memory mapped hardware）相关的场合；和非本地跳转（setjmp 和 longjmp）相关的场合。

3. const volatile

   const表示在当前程序中只读，volatile表示不能优化访存，但是外部操作可能修改，中断服务

#### <a name="hello">new与malloc区别</a>

1. new是操作符，malloc是库函数

2. new返回相应对象的指针，而malloc返回void*

3. new如果产生问题会std::bad_alloc，而malloc出问题会返回NULL

4. new会调用构造函数，malloc不会

#### 指针和引用的区别

1. 指针是对象的地址，而引用是一个对象的别名

2. 指针可以不不初始化，引用必须进行初始化

3. 指针可以指向空，而引用不能为空引用，用方法可以产生空引用

   ```C++
   T& NullRef()
   {
   	return *static_cast<T*>(nullptr);
   }
   ```

   

4. 指针具有顶层const和底层const两种用法，而引用只具有底层const熟悉，因为引用一经绑定就无法改变，不必有顶层const

5. 指针相较引用更为灵活，而引用更为安全

#### 指针和数组   

指针是一种复合类型，他引用每种类型的对象

数组是相同元素的集合

两者是完全不同的类型

数组名可以在某些情况下退化成指针常量

作为函数参数时会退化

#### 内联函数有什么优点？内联函数与宏定义的区别？

1. 宏在预编译期展开，内联函数可能会在编译器展开在函数调用的地方，inline关键词只是建议编译器做内联展开。
2. 宏可以在当前作用域生成变量，内联函数则不能
3. 宏定义无法检查参数类型，它只进行符号的替换。内联函数是函数，所以会进行类型检查
4. 过多的内联代码会使得原本可以存储在指令缓存的指令分散，降低了缓存的命中率。
5. inline会导致代码提及膨胀，使得库的体积变大，造成额外的换页行为，进而可能会导致数据缓存的命中率降低。
6. inline可以减少调用的开销，如上下文的保存与恢复
7. inline允许编译器进一步的优化

#### C++内存

1. 堆区、栈区、全局区(.data)、常量区(.rodata)

   堆区存放动态分配的内存，调用malloc分配内存

   栈区 函数的参数，局部变量

   常量区 存放常量 const  int   "12345"等

   全局区 已经初始化或未初始化的全局变量或局部静态变量

####    strcpy实现

1. 不考虑内存重叠

```C++
char* strcpy(char* dst, const char* src){
    assert((src != NULL) && (dst !=NULL);
    char* result = dst;
    while((*dst++ = *src++) != '\0');
    return result;
    
}
```

[1] 检测传入的指针是否为空，使用assert说明合法性应该有用户保证

[2] result用来返回原始的dst的位置，用于链式表达式

[3] while用来copy并且最后在dst上添上'\0'后终结

2. 考虑内存重叠

```C++
char* my_strcpy(char* dst, const char* src) {
	assert((src != NULL) && (dst != NULL));
	char* result = dst;
	size_t size = strlen(src) + 1;
	if (dst > src && dst < src + size ) {
		dst = dst + size - 1;
		src = src + size - 1; //移动到'\0'处
		while (size--)
			*dst-- = *src--;
	}
	else {
		while (size--)
			*dst++ = *src++;
	}
	return result;
}
```

#### strcat函数实现

```C++
char* strcat(char* dst, const char* src){
    assert((src != NULL) && (dst != NULL));
    char* result = dst;
    while(*dst!= '\0')
        ++dst;
    while((*dst++ = *src++) != '\0');
    
    return result;
}
```

#### strcmp函数实现

```C++
int strcmp(const char* str1, const char* str2){
    while((*str1 != '\0') && (*str1 = * str2)){
        str1++;
        str2++;
    }
    if(*(unsigned char*)str1 > *(unsigned char*) str2)
        return 1;
    else if(*(unsigned char*)str1 < *(unsigned char*) str2)
        return -1;
    else 
        return 0;
    
}
```