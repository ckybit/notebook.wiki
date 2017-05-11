### tmux

- 杂项

  ```
  tmux ls
  tmux attach-session -t 0
  tmux new-session -s name
  tmux kill-session -s session-name
  ctrl + b + [  //copy,空格开始
  ctrl + b + ]  //paste,会车结束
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
  set-option -g allow-rename off //让窗口名字保持不变
  ```

- 会话

  ```
  tmux new -s <name-of-my-session> // 从终端开启一个会话
  ctrl + b + : ,new -s <name-of-my-new-session> //从当前会话开启一个新的会话
  ctrl + b + s //选择会话
  tmux attach // 接入会话
  ```

- 时钟

  ```
  ctrl + b + t //显示时间，当作屏保
  ```


- 配置文件（~/.tmux.conf）

  ```

  ```

  ​