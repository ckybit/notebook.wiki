### vim learning

- **registers**  
[more about vim registers](http://blog.csdn.net/li744831579/article/details/8887166)
  1. vim有12个粘贴板，分别是0、1、2、...、9、a、“、＋；用:reg命令可以查看各个粘贴板里的内容。在vim中简单用y只是复制到“（双引号)粘贴板里，同样用p粘贴的也是这个粘贴板里的内容；
  2. 要将vim的内容复制到某个粘贴板，需要退出编辑模式，进入正常模式后，选择要复制的内容（j进入可视模式下进行选择。），然后按"Ny完成复制，其中N为粘贴板号(注意是按一下双引号然后按粘贴板号最后按y)，例如要把内容复制到粘贴板a，选中内容后按"ay就可以了，有两点需要说明一下：
    * “号粘贴板（临时粘贴板）比较特殊，直接按y就复制到这个粘贴板中了，直接按p就粘贴这个粘贴板中的内容；
    * +号粘贴板是系统粘贴板，用"+y将内容复制到该粘贴板后可以使用Ctrl＋V将其粘贴到其他文档（如firefox、gedit）中，同理，要把在其他地方用Ctrl＋C或右键复制的内容复制到vim中，需要在正常模式下按"+p
  3. 要将vim某个粘贴板里的内容粘贴进来，需要退出编辑模式，在正常模式按"Np，其中N为粘贴板号，如上所述，可以按"5p将5号粘贴板里的内容粘贴进来，也可以按"+p将系统全局粘贴板里的内容粘贴进来。

  ```
  "ay
  ```
  将复制的文本放置在a寄存器中（会覆盖原来的内容）
  ```
  "Ay
  ```
  将复制的文本追加到a寄存器中

  ​

  ```
  :register name
  ```

  查看指定寄存器的内容

  ​

  ```
  :5put a
  ```

  将文本粘贴到第5行的后面

  ​

  ```
  :5put! a
  ```

  将文本粘贴到第5行的前面

  ​

  ```
  "ap
  "aP
  ```

  将文本粘贴到光标之后、之前

  ​

  ```
  ".p
  ```

  粘贴上次插入的文本

  ```
  "*p
  ```

  粘贴系统剪贴板中的内容

- 光标 cursor

  ```
  set guicursor=mode:style[-highlight],mode:style[-highlight],...
  ```

  ```
  :help guicursor
  ```

  ```
  :set cursorline // 高亮光标行
  :set cursorcolumn //高亮光标列
  ```

- 滚动屏幕

  ```
  :set scroll=10 //一次滚动10行，ctrl ＋ u／d
  ```

  ```
  z + enter //将光标行放在屏幕顶端
  8z + enter //将第8行放在屏幕顶端
  z- //将指定行放在屏幕底部，光标跳到该行第一个非空白字符处
  zb  //同上，光标的位置保持不变
  z. //将当前行置为屏幕中间
  ctrl + f //下翻
  ctrl + b //上翻
  ```

- 键盘映射 map

  ```
  :map <F5> i{<esc>ea}<esc>   将单词用花括号括起来
  ```

  ```
  <ESC> ： escape
  <CR> :回车
  <C-ESC>: ctrl + esc
  <S-F1>: Shift-F1
  对于mac用户，可用<D>代表command键
  <M-key> or <A-key>: Alt
  ```

  ```
  :h key-notation
  ```

- 语法高亮 syntax highlight

  ```
  :highlight
  ```

  ```
  :highlight group definition

  其中group 是指语法元素

  Cursor: 光标下的字符
  Directory: 目录名称
  ErrorMsg:在最低行显示的错误信息
  IncSearch:增量查找的匹配结果
  ModeMsg:在左下角显示的模式名称
  MoreMsg:显示更多信息时的提示
  Visual:在可视化模式下被选中的文本

  其中definition是指具体定义
  :highlight Normal ctermfg=black ctermbg=yellow  //黄底黑字的终端
  vim 识别三种不同的终端：term：黑白终端 cterm：彩色终端 gui：Gvim窗口
  term： 可以定义字体显示为：bold,underline,reverse,italic,standout
  :highlight Keyword term=reverse,bold
  ```

  ```
  :help group-name
  ```

  ```
  :colorscheme + tab  //可以遍历所有已安装的配色
  :set background //设置背景颜色
  ```

- 大小写转换

  ```
  ~ //单个
  g~~ //整行
  ```

- 搜索并替换

  ```
  :[range]s/old/new

  :%s/return/fanhui    //替换每一行的第一个return -> fanhui
  :%s/return/fanhui/g  //替换所有行的所有return -> fanhui
  :s/return/fanhui     //替换当前行的第一个return -> fanhui
  :s/return/fanhui/g   //替换当前行的所有return -> fanhui
  :1,20s/return/fanhui //替换1到20行的第一个return -> fanhui

  也可以用 # 来作为分隔符，此时命令中间的/不会作为分隔符
  :s#vivian/#sky/#   //替换当前行的第一个vivian/ -> sky/
  ```

- 匹配

  ```
  be,bebe,bebebe...
  ://(be/)*
  be,bee,beee...
  :/be/+
  :/strings/=  equles: string or strings
  :/be/{2,4}  bee,beee,beeee
  :/one/|two
  ```

- 操作范围

  ```
  e: 从光标所在位置到该字的最后一个字符
  w: 从光标所在位置到下一个字的第一个字符
  b: 从光标所在位置到前一个字的第一个字符
  $:
  0:
  (: 从光标所在位置到该句子的最后一个字符
  ): 从光标所在位置到该句子的第一个字符
  {:
  }: 段落
  gg:
  G:
  I: 行首插入
  A: 行尾插入
  O: 上一行
  P: 粘贴到上一行
  ```

- 括号等的跳转

  ```
  % 跳转到相配对的括号
  gD 跳转到局部变量的定义处
  '' 跳转到光标上次停靠的地方, 是两个', 而不是一个"
  mx 设置书签,x只能是a-z的26个字母
  `x 跳转到书签处("`"是1左边的键)
  > 增加缩进,"x>"表示增加以下x行的缩进
  < 减少缩进,"x<"表示减少以下x行的缩进

  { 跳到上一段的开头
  } 跳到下一段的的开头
  ( 移到这个句子的开头
  ) 移到下一个句子的开头

  [[ 跳转至上一个函数(要求代码块中'{'必须单独占一行)
  ]] 跳转至下一个函数(要求代码块中'{'必须单独占一行)

  C-] 跳转至函数或变量定义处
  C-O 返回跳转前位置 
  C-T 同上 
  nC-T 返回跳转 n 次

  0 数字0,跳转至行首 
  ^ 跳转至行第一个非空字符 
  $ 跳转至行尾

   ci'、ci"、ci(、ci[、ci{、ci< - 分别更改这些配对标点符号中的文本内容
    di'、di"、di(或dib、di[、di{或diB、di< - 分别删除这些配对标点符号中的文本内容
    yi'、yi"、yi(、yi[、yi{、yi< - 分别复制这些配对标点符号中的文本内容
    vi'、vi"、vi(、vi[、vi{、vi< - 分别选中这些配对标点符号中的文本内容
    另外如果把上面的 i 改成 a 则可以连带配对的标点一起操作～～
    比如要操作的文本如下：111"222"333
    将光标移到"222"的任何一个字符处输入命令: di" ,文本会变成： 111""333
    若输入命令: da" , 文本会变成： 111333
    比如我想将第9行到第15行的数据复制到第16行:
    ：行号9，行号15  copy   行号16        #将行号9到行号15的内容复制到行号16所在行的后面。
    ：行号9，行号15  move  行号16       #将行号9到行号15的文本内容移动到行号16所在行的后面。
  ```
* 缩进配置
```
set tabstop=4
```
* 多行编辑
```
ctrl + v // 进入编辑visual 模式
选中需要编辑的区域
进行编辑操作//shift + v 为插入，dd等等
```

* 屏幕分割
```
:sp
:vsp
前缀为ctrl + w
:close //关闭窗口
:only //关闭出当前窗口外的所有窗口
:new //用分割形式新建文件
:qall //退出所有
:wall //保存所有
vim -o one.txt two.txt three.txt //在终端下一次性打开三个文件并使用分割形式显示