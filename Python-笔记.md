* 汉字不兼容问题
``` 
import sys
reload(sys)
sys.setdefaultencoding("utf8")
```

* enumerate
```
list = [1,2,3,4,5,6]
for i,j in enumerate(list)
    print(i,j)
>>>0,1
>>>1,2
...
>>>5,6
```
* python 读取json
```
import json
import time
def store(data):
    with open('data.json','w') as json_file:
        json_file.write(json.dumps(data))

def load():
    with open('data.json') as json_file:
        data = json.load(json_file)
        return data

if __name__ == "__main__":
    data = {}
    data["last"] = time.strftime("%Y%m%d")
    store(data)
    data = load()
    print data["last"]
```

* dict
    
    * key:value pairs,{key1:value1,key2:value2,...}
       ```
       tel = {'jack':1,'cky':2} 
       ```
    * keys
       对一个字典执行keys()将返回一个字典中所有关键字组成的无序列表（如想排序，使用sort）
       ```
       tel.keys()
       ```
    * in
       检查字典中是否存在某个关键字
       ```
      'cky' in tel
       ```
    * del
      ```
      del tel['jack']
      ```
    * dict
      ```
      dict([('sape',4139),('guido',11)])
      ```

* zip
    ```
    x = [1,2,3]
    y = [4,5,6]
    z = [7,8,9]
    xyz = zip(x,y,z)
    print xyz
    >>>[(1,4,7),(2,5,8),(3,6,9)]
    ```
    ```
    x = [1,2,3]
    y = [1,2,3,4]
    xy = zip(x,y)
    print xy
    >>>[(1,1),(2,2),(3,3)]
    ```
    ```
    x = [1,2,3]
    x = zip(x)
    print x
    >>>[(1,),(2,),(3)]
    ```
* super (调用父类，代码复用)
    ```
    class A(object):
        def __init__(self):
            print "enter A"
            print "leave A"
    class B(A):
        def __init__(self):
            print "enter B"
            super(B,self).__init__()
            print "leave B"

* assert 
```
assert 1 == 1
assert len(['my boy',12]) < 10
```
添加参数 
```
assert expression [, arguments]
assert len(lists) >= 5 , '列表元素个数小于5'
assert a == b , 'a 不等于 b'
```
* 给字符串前面补零 
```
n = '123'
s = n.zfill(5)
assert s == '00123'

n = '-123'
s = n.zfill(5)
assert s == '-0123'

n = 123
s = "%05d" % n
assert n == '00123'
```

* 测试时间 
```
import time
start = time.clock()
end = time.clock()
print "read: %f s" %s (end - start)
read: 6.760052
```
* 查看变量类型
```
import types

a = 0
print type(a)
if type(a) is type.IntType:
    print "the type of a is int"
if isinstance(a,int):
    print "the type of a is int"
```


