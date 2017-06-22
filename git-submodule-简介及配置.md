### 使用场景：
某个项目需要包含并且使用另一个项目
第三方库，多个app的公共库
需要把它们做成两个独立项目，同时需要在一个项目中使用另一个

### git submodule作用：
允许你将一个 Git 仓库作为另一个 Git 仓库的子目录。 它能让你将另一个仓库克隆到自己的项目中，同时还保持提交的独立。

### 如何使用：
添加git submodule引用  
> git submodule add https://xxxx/l-lib-android  

这个url要用项目成员都能访问的url  
第一次添加后，目录下会多出两个文件：  
`l-lib-android` 项目文件夹记录，类似下面这种，包含某个提交的md5记录。如果你在本地目录修改了这个子模块的东西并且没有提交，后面会跟——dirty  
> Subproject commit cb141fff540209561225077d2db7c4cc2369dc3f  
> Subproject commit cb141fff540209561225077d2db7c4cc2369dc3f ——dirty  

`.gitmodules`  项目 URL 与已经拉取的本地目录之间的映射

    [submodule "l-lib-android"]
	path = l-lib-android
	url = https://xiaolvyun.baidu.com/git/waimai/native/l-lib-android
  
### 当你拉取一个有submodule的工程时，需要执行以下命令来初始化
git clone时自动拉取submodule  
   > git clone --recursive  

git 拉取工程后初始化  
   > git submodule init  

检查每个目录下的submodule并更新到你本地文件保存的版本（如果子模块有改动一定要先保存改动，这个操作会覆盖子模块已有文件！）  
   > git submodule update --remote  


[git submodule官方中文文档](https://git-scm.com/book/zh/v2/Git-%E5%B7%A5%E5%85%B7-%E5%AD%90%E6%A8%A1%E5%9D%97)