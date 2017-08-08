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

* int与string 互相转换
```
#include <sstream>
void int2str(const int &int_temp,string &string_temp)
{
        stringstream stream;
        stream<<int_temp;
        string_temp=stream.str();   //此处也可以用 stream>>string_temp
}

void str2int(int &int_temp,const string &string_temp)
{
	stringstream stream(string_temp);
	stream>>int_temp;
}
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
```
class MyClass{
public:
    MyClass()=default;  //同时提供默认版本和带参数版本，类型是POD的
    MyClass(int i):data(i) {}
    MyClass(const MyClass&)=delete;  //限制默认函数的生成。以往的做法是将拷贝构造函数声明为private的并且不提供实现。一旦函数被deltete，那么重载该函数也是非法的。
    MyClass(char c)=delete; // 删除char版本的构造函数，避免隐式类型转换。
private:
    int data;
};
delete 作为类的关键字 =delete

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
//当函数形参是引用的时候，实参不能是右值（譬如表达式，但const情况除外）
//什么时候将创建临时变量？1:实参的类型正确，但不是左值 2:实参的类型不正确，但可以转化成正确的类型（这都是在const的前提下）
//简而言之，如果接受引用参数的函数的意图是修改作为参数传递的变量，则创建临时变量将阻止这种意图的实现

//将参数声明为常量数据的引用的理由:
//1:使用const可以避免无意中修改数据
//2:使用const使函数可以处理const和非const实参，否则只能接受非const数据
//3:使用const引用使函数可以正确的生成并使用临时变量

//应避免返回函数终止时不再存在的内存单元的引用。
```

* 函数模版 
```
template<typename T>
void swap(T &a,T &b){
    T tmp;
    tmp = a;
    a = b;
    b = tmp;
}
//最终的代码不包含任何模版，而只包含了为程序生成的实际函数。
//模版的局限性如下
template<typename T>
void f(T a,T b){
    a = b;         //what if T is an array? error !
}              
//两种解决方案 1:为特定的类型重载运算符 2：为类型提供具体化的模版定义
//1:对于给定的函数名，可以有非模版函数、模版函数、和显示具体化模版函数以及他们的重载版本。
//2:显示具体化的原型和定义应以template<>打头，并通过名名称来指出类型。
//3:编译器寻找优先级：非模版函数 > 具体化模版函数 > 模板函数
void swap(job&,job&); //normal

template<typename T>
void swap(T&,T&); //template

template<> void swap<job>(job&,job&); //explicit specialization 
template<> void swap(job&,job&);// for simple

//实例化和具体化 
//代码中包涵函数模版本身不会生出函数定义。编译器使用模版为特定类型生成函数定义时，得到的是模版实例。
//注意以下的区别
tempalte<> void swap(int&,int&); explicit specialization
template void swap(int&,int&); explicit instantiation
```

* 类访问控制
private: 只能由该类中的函数、其友元函数访问。不能被其他任何访问，包括该类的对象。 
protected: 可以被该类中的函数、子类的函数、其友元函数访问。 （但是在子类构造函数中使用：这种构造方法不能访问到）
public:  
private属性不能够被继承 
使用private继承。父类的protected和public属性在子类中均变为private。 
使用protected继承。父类的protected和public属性在子类中变为protected。
使用public继承。父类的属性不改变。 


