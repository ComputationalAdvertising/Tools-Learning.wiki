Welcome to the Tools-Learning wiki!
### Vim配置与使用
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

### Vim中文帮助文档
+ 下载
   + [Vim Documentation Chinese Version](http://en.sourceforge.jp/projects/sfnet_vimcdoc/downloads/vimcdoc/1.5.0/vimcdoc-1.5.0.tar.gz/)
+ 内容加载
   + 解压：tar -zxvf vimcdoc-1.5.0.tar.gz
   + 解压后其中有个doc文件夹, 将其中的内容全部复制到~/.vim/doc, 或者vim安装目录下的doc目录中, 此时vim中的help信息已经是中文的了
+ 注意
   + 如果无法显示中文, 在~/.vimrc中增加下面这句试试: set helplang=cn
   + 帮助文件的文本是utf-8编码的, 如果想用vim直接查看, 需要在~/.vimrc中设置: set encoding=utf-8