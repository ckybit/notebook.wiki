reference: 

http://rogerdudler.github.io/git-guide/index.zh.html
* 创建新文件夹，打开，然后执行
 ```
git init
```

* 检出仓库
```
git clone username@host:/path/to/repository
```

* 工作流
本地仓库由git维护的三课树组成。第一个是工作目录，持有实际文件。第二个是暂存区(Index) ，像个缓存区域，临时保存你的改动。最后是head，指向你最后一次提交的结果。
working dir (add) --> Index (commit) --> Head

* 添加和提交
提出更改，把他们添加到暂存区。使用如下命令：
```
git add <filename>
git add *
```
将改动提交到Head。使用如下命令：

```
git commit -m "代码提交信息"
```

将改动提交到远端仓库。使用如下命令：
```
git push origin master  //可以把master换成任何你想要推送的分支
```
如果你还没有克隆现有仓库，并想将你的仓库连接到某个远程服务器，可以使用如下命令添加：
```
git remote add origin <server>
```

* 分支
```
git checkout -b feature_x
git checkout master
git branch -d featrue_x
git push origin <branch>
```



* upload a new branch
```
git init
git add *
git branch test
git checkout test
git remote add origin https://github.com/yangxiaoyan20/BowlingScore.git
git push origin test
```

* 上传一个与master相关的分支（该分支是从master中git clone得到，相关信息在.git文件中
```
git add .
git commit -m "test"
git branch test
git checkout
git push origin test
```
