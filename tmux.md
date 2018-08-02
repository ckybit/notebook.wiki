### tmux

- 杂项

  ```
  tmux ls
  tmux attach-session -t 0
  tmux new-session -s name
  tmux kill-session -s session-name
  ctrl + b + [  //copy,空格开始
  ctrl + b + ]  //paste,会车结束
  ctrl + b + [  //可以往上翻
  ```

  ​


- 窗格

  ```
  ctrl + b + % //竖直分割
  ctrl + b + - //水平分割
  ctrl + b + 箭头 // 左右移动
  ```

- 窗口

  ```
  ctrl + b + c //新建窗口
  ctrl + b + , //设置窗口名称
  ctrl + b + n //选择下一个窗口
  ctrl + b + l //最近一次活跃窗口之间进行切换
  ctrl + b + 数字 //选择几号窗口
  ctrl + b + & //关闭窗口
  ctrl + b + w //以菜单方式显示以及选择窗口
  ctrl + b + f //在所有窗口中查找内容
  set-option -g allow-rename off //让窗口名字保持不变
  ```

- 会话

  ```
  tmux new -s <name-of-my-session> // 从终端开启一个会话
  ctrl + b + : ,new -s <name-of-my-new-session> //从当前会话开启一个新的会话
  ctrl + b + s //选择会话
  tmux attach // 接入会话
  ctrl + b + L // 返回上一次的会话
  ```

- 时钟

  ```
  ctrl + b + t //显示时间，当作屏保
  ```


- 配置文件（~/.tmux.conf）

  ```

  ```

  ​