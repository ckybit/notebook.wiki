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

