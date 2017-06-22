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

其它命令：  
    git submodule init  
    git submodule update --remote  
    git clone --recursive  