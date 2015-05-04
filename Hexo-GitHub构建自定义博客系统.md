## Hexo+GitHub构建自定义博客系统

#### author: zhouyongsdzh@foxmail.com
#### date:2015-05-03

-----------------------------------

### 必备软件

+ nodejs
  + hexo是机遇nodejs的，必须首先安装nodejs
+ git
  + hexo提交部署github需要使用git工具，需要安装git
+ homebrew
  + mac本可通过homebrew来安装其它软件，安装/更新/卸载方便简易
+ hexo
  + 可食用nodejs自带的npm安装
+ 软件安装顺序
  + homebrew -> nodejs -> git -> hexo

### 安装软件

+ 安装homebrew
   + mac自带ruby脚本功能，一句话搞定
   + ```ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"```

+ 安装nodejs
   + 使用brew命令：brew install node

+ 安装git
	+ 使用brew命令：sudo brew install git

+ 安装hexo
	+ 在线安装hexo: npm install －g hexo （参数－g hexo不可少）
	+ 初始化hexo并指定安装目录: hexo init ~/hexo-github 
	+ 进入hexo使用目录：cd ~/hexo-github
	+ 安装hexo其它node模块: npm install

### Hexo模块

+ hexo模块介绍，进入我们安装的目录~/hexo-github，可以看到以下模块

	+ _config.yml： 全局配置文件
	+ source： 存放博客正文内容
	+ source/_posts：存放博客发布版的文件箱
	+ source/_drafts：存放博客的草稿箱（如果没有_drafts可自建）
	+ themes： 存放皮肤主题
	+ themes/landscape：默认皮肤

> _posts目录：Hexo是一个静态博客框架，因此没有数据库。文章内容都是以文本文件方式进行存储的，直接存储在_posts的目录。Hexo天生集成了markdown，我们可以直接使用markdown语法格式写博客，例如:hello-world.md。新增加一篇文章，就在_posts目录，新建一个xxx.md的文件.
>
> themes目录：用于存放皮肤，包括一套javascript＋css样式和基于EJS的模版设置。在themes目录下，通过创建子目录，可创建一套新的皮肤，也可在landscape中修改。

+ 全局配置：_config.yml
	
	_config.yml是全局的配置文件，很多的网站配置都在这个文件中定义。
	+ Site：站点信息，包括标题、子标题、描述、作者、语言、时区等基本信息；
	+ URL：指定URL访问路径
	+ Directory：正文的存储目录
	+ Writing：写博客设置，文章标题、分类图、标签图
	+ Category & Tag：目录与标签，默认分类、分类图、标签图
	+ Pagination：分页设置，每页显示数量
	+ Date/Time Format：日期／时间格式
	+ Extensions：扩展功能，如安装插件、皮肤主题更换等
	+ Deployment：部署配置，用于GitHub发布

### Hexo命令行使用

+ 查看命令行帮助：hexo help

```
➜  hexo-github  pwd
/Users/user_name/hexo-github
➜  hexo-github  hexo help
Usage: hexo <command>

Commands:
  clean     Removed generated files and cache.
  config    Get or set configurations.
  deploy    Deploy your website.
  generate  Generate static files.
  help      Get help on a command.
  init      Create a new Hexo folder.
  list      List the information of the site
  migrate   Migrate your site from other system to Hexo.
  new       Create a new post.
  publish   Moves a draft post from _drafts to _posts folder.
  render    Render files with renderer plugins.
  server    Start the server.
  version   Display version information.

Global Options:
  --config  Specify config file instead of using _config.yml
  --cwd     Specify the CWD
  --debug   Display all verbose messages in the terminal
  --draft   Display draft posts
  --safe    Disable all plugins and scripts
  --silent  Hide output on console

For more help, you can use 'hexo help [command]' for the detailed information
or you can check the docs: http://hexo.io/docs/
```