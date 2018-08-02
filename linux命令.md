### linux 命令

- **grep**

  ```
  grep apple fruitlist.txt //在fruitlist.txt中查找单词"apple"
  grep -i apple fruitlist.txt //忽略大小写
  grep -nr apple * //递归搜索所有目录
  ```

  grep的一些常用参数

  ```
  -A num, --after-context=num: 在结果中同时输出匹配行之后的num行
  -B num, --before-context=num: 在结果中同时输出匹配行之前的num行，有时候我们需要显示几行上下文。
  -i, --ignore-case: 忽略大小写
  -n, --line-number: 显示行号
  -R, -r, --recursive: 递归搜索子目录
  -v, --invert-match: 输出没有匹配的行
  ```

- **pipe 管道**

  管道操作就是把前面一条命令的输出作为后面一条命令的输入，从而把很多简单的命令组合起来完成复杂的功能。

  ```
  grep apple fruitlist.txt | grep -v pineapple  //要A不要B
  ```

- **重定向**

  ```
  > 覆盖
  >> 追加
  ```

  ```
  grep apple fruitlist.txt | grep -v pineapple > apples.txt
  ```

- 终端常用快捷键

  ```
  control + w  //剪切前面一个单词
  alt ＋ d // 剪切光标之后一个词
  control + u  //从当前光标向左剪切全部命令
  control + k  //从当前光标向右剪切全部命令
  ctrl + h // 向左删
  ctrl + d // 向右删
  
  移动
  ctrl + b //  left
  ctrl + f //  rifht
  alt + b //   向前移动一个词
  alt + f //   向后移动一个词
  esc + b //   
  esc + f //
  ctrl + a //  行首
  ctrl + e //  行尾
  ctrl + h //
  ctrl + d //
  ctrl + 
  !!  //重复上一个命令
  ^old^new^  //把上一条命令中的old替换为new再执行
```
  ctrl + z  //终端程序放到后台，唤醒使用"fg"命令
  jobs
  apropos cmd  // 显示cmd(一个命令)的相关信息
  whatis ls  
  man ls
  ctrl + l  //清屏
  ctrl +-   //放大缩小
  ctrl + 0  //恢复正常

```
  ​



- top

  - **d： 指定每两次屏幕信息刷新之间的时间间隔**
  - **p： 通过指定监控进程ID来仅仅监控某个进程的状态**
  - **q：该选项将使top没有任何延迟的进行刷新。如果调用程序有超级用户权限，那么top将以尽可能高的优先级运行**
  - **S： 指定累计模式**
  - **s ： 使top命令在安全模式中运行。这将去除交互命令所带来的潜在危险**
  - **i： 使top不显示任何闲置或者僵死进程**
  - **c： 显示整个命令行而不只是显示命令名**

  shift +M:按照内存使用进行排序 
  shift+P:按照cpu时间排序 
  shift+T:按照cpu累计使用时间

- vmstat

- netstat

- iostat

- sar

- 硬件

  ```
  dmidecode | grep -P  'Maximum\s+Capacity'
  dmidecode | grep -A16 "Memory Device$"
  ```

- cpu相关

  - top

  - htop

  - nice

    ```
    -19 -- 20 (越小优先级越高)
    nice ./a.out    //不用nice，默认＝0，用了nice，默认为10
    renice +101234  //pid = 1234
    ```

  - cpulimit

    ```
    cpulimit -l 50 ./a.out    //将a.out 控制在50％以内
    cpulimit -l 50 -p 1234
    ```
  - 查看cpu信息
    ```
    cat /proc/cpuinfo
    ```
* find 
* 解压 
``` 
tar zxvf xxx.tgz
```
* 统计文件夹下的文件的个数 
```
ls images | wc -l
ls -l | grep "^-" | wc -l //只保留一般文件
ls -l | grep "^d" | wc -l //只保留目录
```
* 查看文件大小 
```
du -sh  //查看当前文件夹大小
du -sh * | sort -n //统计当前文件夹大小，并按文件大小排序
```

* ps 
```
ps -A  //显示所有进程，相当于-e
ps -f  //全部列出 
ps -o  //用户自定义格式
ps -aux //显示所有包含其他使用者的行程
ps U yolochen   //显示该用户下的所有进程
ps -eo pid,stat,pri,uid --sort uid  //查看当前系统进程的uid,,,以uid号排序
ps -ef | grep svn  //查找svn进程
ps -ef | grep svn -c  //查找svn进程个数

* 解压当前目录下的所有压缩文件并重命名
```
find -name "*.zip" -exec unzip {} -d {}"w" \;
```

* Argument list too long
```
find -name "*.jpg" | xargs rm
find ./ -name “*.txt” -exec rm {} 
ls *.jpg | xargs rm

* shell 循环
```
for f in /tmp/*; do echo "going to do: rm $f"; rm $f; done
```
