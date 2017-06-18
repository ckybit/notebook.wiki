* 查看int，long long 的最大值 
```
#include <climits>
int n_int = INT_MAX;
int ll_int = LLONG_MAX;
```

* 用cout 输出8进制，16进制 
```
using namespace std;
cout << oct << 42 << endl; //8
cout << hex << 42 << endl; //16
```

* getling()、get()
```
//cin 使用空白（空格、制表符、换行符）来确定字符串的结束位置。所以要输入带空格的一句话，不能直接使用cin
//发送个cin的输入被缓冲，只有按下回车后，输入的内容才会被发送给程序。
//bu==补救上一条，想要逐个字符输入的话，用cin.get(ch),这样可以接受空格，但是输入仍然被缓冲，即要输入换行才结束输入
//每次读取一行：getline(),get().这两个函数读取一行输入，直到到达换行符。然后，getline将换行符丢弃，而get将换行符保留在输入队列中
cin.getline(name,20);
cin.get(name,20).get();
cin >> year;
//输入队列中会保留一个换行符，需要去掉
cin.get() or cin.get(ch);
```

* c++11 新特性：raw字符串
``` 
cout << R"( Jim "king" tutt "\n" instead of end.)" << endl;
//R"( )" 为起止符
```

* new和delete 
```
int *ps = new int;
delete ps;  // ok
int t;
int *pi = &t;
delete pi; // wrong,cause delete can only used for address which is allocate by new
int* psome = new int [10];
delete [] some;
```

* vector,array 的成员访问中，at在运行期间捕获非法索引

* 函数指针
```
//函数的地址是存储其机器语言代码的内存的开始地址。
//获取函数的地址的方法：使用函数名即可（后面不跟参数）。
//声明函数指针：
double pam(int); //function prototype
double (*pf)(int); //function point
pf = pam;
double y = (*pf)(5);
double z = pf(5);

const double* f1(const double ar[],int n);
const double* f2(const double [],int);
const double* f3(const double*,int);
const double* (*pa[3])(const double*,int) = {f1,f2,f3};

const double* px = pa[0](av,3);
```

* inline function 
```
//执行到函数调用指令时，程序将在函数调用后立即存储该指令的内存地址，并将函数参数复制到堆栈，然后跳到标记函数起点的内存单元，
//执行函数指令代码，然后跳回到地址被保存的指令处。    这些操作时耗时的
//内联函数，编译器将使用相应的函数代码替换函数调用，时间效率提升，但是占用更多内存。
//在函数声明前加上关键字inline
//内联函数不能递归
inline double square(double x){
    return x * x ;
}
```

* 引用 
```
//引用是已定义的变量的别名
//必须在声明引用时将其初始化，而不能像指针那样，先声明，再赋值。
int rat;
int & rodent = rat;
//引用更接近const指针，必须在创建时进行初始化，一旦与某个变量关联起来，就将一直效忠于它。


