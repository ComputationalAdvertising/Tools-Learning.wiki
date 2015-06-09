Welcome to the Tools-Learning wiki!
### Vim配置与使用

#### 安装scala插件
+ 参考链接：[vim中安装scala插件](http://blog.csdn.net/chenxingzhen001/article/details/25873095)

#### 安装python插件
+ 下载插件包
   + 地址：https://github.com/vim-scripts/Pydiction
   + git clone https://github.com/rkulla/pydiction.git
+ 三个主要文件
   + `python_pydiction.vim`: vim插件
   + `complete_dict`: python关键字与模块列表
   + `pydiction.py`: python脚本，可以添加更多模块

>_注：通过修改complete_dict和pydiction.py文件，可添加额外模块的补全功能_

+ 配置
  + 查看家目录下是否有.vim目录，若没有则创建
      + mkdir  -p  ~/.vim/after/ftplugin/pydiction
  + 把上面下载的三个文件放到指定的位置
      + mv python_pydiction.vim ~/.vim/after/ftplugin/
      + mv complete-dict pydiction.py ~/.vim/after/ftplugin/pydiction/
  + 修改 ~/.vimrc文件，若没有则创建，在该文件中添加下面两行
      + filetype plugin on
      + let g:pydiction_location='~/.vim/after/ftplugin/pydiction/complete-dict'

>参考链接：[Vim编写Python自动补全](http://www.linuxidc.com/Linux/2014-04/99669.htm)

#### C/C++自动补全插件：OmniCppComplete
+ 
### Vim中文帮助文档
+ 下载
   + [Vim Documentation Chinese Version](http://sourceforge.net/projects/vimcdoc/files/vimcdoc/1.8.0/vimcdoc-1.8.0.tar.gz)
+ 内容加载
   + 解压：tar -zxvf vimcdoc-1.8.0.tar.gz
   + 进入目录，阅读INSTALL文件，执行./vimcdoc.sh -i 脚本会根据vim路径自动安装doc，安装完成后，可在vim中输入':help ff'验证是否是中文
+ 注意
   + 如果无法显示中文, 在~/.vimrc中增加下面这句试试: set helplang=cn
   + 帮助文件的文本是utf-8编码的, 如果想用vim直接查看, 需要在~/.vimrc中设置: set encoding=utf-8

### Vim中实现跳转：ctags使用
>tags文件是由ctags程序产生的一个索引文件, ctags程序其是叫"Exuberant Ctags", 是Unix上面ctags程序的替代品, 并且比它功能强大, 是大多数Linux发行版上默认的ctags程序. 那么tags文件是做什么用的呢? 如果你在读程序时看了一个函数调用, 或者一个变量, 或者一个宏等等, 你想知道它们的定义在哪儿, 怎么办呢? 用grep? 那会搜出很多不相干的地方. 现在流行用是的"Ctrl-]", 谁用谁知道呀, 当光标在某个函数或变量上时, 按下"Ctrl+]", 光标会自动跳转到其定义处, 使用"Ctrl+T" 退回原处。可在":help usr_29" 中查看使用方法。

+ 下载&安装
   + 下载 [ctags-5.8.tar.gz](http://sourceforge.net/projects/ctags/files/ctags/5.8/ctags-5.8.tar.gz/download?use_mirror=jaist)
   + 解压，进入ctags-5.8，分别执行：./configure, make, make install
   + 默认安装在/usr/local/bin/*目录下，在~/.profile中添加 export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
   + 执行 source ~/.profile, 验证 ctags --version,  如果是5.8版本，说明安装成功
   + 在${HOME}/.vimrc中添加ctags路径： let Tlist_Ctags_Cmd="/usr/local/bin/ctags"

>Notion:因为mac自带的ctags程序（在/usr/bin目录下）不是exuberant ctags，因此，最初`which ctags`时，显示的是'/usr/bin', 因此需要将ctags的默认路径切换为刚安装的/usr/local/bin上，否则执行错误。

+ 使用ctags工具
   + 在源代码文件/src/处（or上层目录）执行ctags -R,会声称一个tags文件，即索引文件。打开/src/目录下的源文件，光标在调用函数位置，"ctrl + ]" 即可显示调用函数的原函数，"ctrl + T"即可从原函数处回到调用位置。

###高效的浏览代码：Taglist

+ 功能
   + 高效地浏览源码, 其功能就像vc中的workspace, 那里面列出了当前文件中的所有宏,全局变量, 函数名等.
+ 下载&安装
   + 地址：[taglist_46](http://sourceforge.net/projects/vim-taglist/files/vim-taglist/)
   + 解压的两个文件taglist.vim 和 taglist.txt 分别放到$HOME/.vim/plugin 和 $HOME/.vim/doc 目录中.
   + ${HOME}/.vimrc中添加taglist配置项，具体配置可见：[vim中taglist配置与使用](http://blog.csdn.net/g_brightboy/article/details/16843899)

### Cscope
+ 功能
   + 
+ 下载与安装
   + 地址：[cscope_15.8](http://sourceforge.net/projects/cscope/postdownload?source=dlp)
   + 安装同ctags，在root权限下


### 主要参考链接
> [手把手教你把Vim改装成一个IDE编程环境(图文)](http://blog.csdn.net/wooin/article/details/1858917)