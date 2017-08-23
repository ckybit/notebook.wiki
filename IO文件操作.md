* fstream 
```
#include <fstream>
string input_path = "detection.txt";
string output_path = "out.txt"
ifstream detection_result(str);
ofstream out;
out.open(str);
if(!detection_result){
    cout << "unable to open detection result" << endl;
}
while(!deteciotn_result.eof()){
    int x;
    detection_result >> x;
    out << x ;
}
detection_result.close();
out.close();
```

* linux访问文件的三种方式  
1. buffer io  
2. mmap  
3. direct io (以O_DIRECT标志调用open函数打开文件，使用direct_io,不再建立cache到DMA的映射，而是进程的buffer映射到DMA。  
              写磁盘减少了用户态到内核态的拷贝过程，提升了写的效率。对于读操作，第一次直接io比带cache的快，但后续的比带cache的慢。)  
http://www.thomas-krenn.com/en/wiki/Linux_Storage_Stack_Diagram

* io处理的层次分为4层  
1. 系统调用层，应用程序使用系统调用指定读写哪个文件，文件偏移是多少  
2. 文件系统层，写文件时将用户态中的buffer拷贝到内核态下，并由cache缓存该部分数据  
3. 块层，管理块设备I/O队列，对I/O请求进行合并、排序  
4. 设备层，通过DMA与内存直接交互，将数据写到磁盘  
* flush刷脏数据的策略   
```
sysctl -a | grep centi  
```
* 物理页与扇区对应关系  
文件系统定义了一个内存页(4kb)与多少个块对应，保存于buffer_head。  
```
cat /proc/slabinfo | grep buffer_head
```
