### 一、如何下载项目 
教程说明：本教程环境是Windows7 64bit下操作，安装的是git windows_x64客户端。
1. 进入源码目录 
在本地安装的git工具中 git Bash命令窗口中，进入到存放app项目源码的目录：
`$ cd /d/android_workspace/app_branch/`
提示：windows下的盘符在git Bash下写为/c/ 或者 /d/进行访问。

2. 克隆项目
`$ git clone https://github.com/chwshuang/itpmp.git`

3. 如果已经下载项目，需要更新最新版本：
    首先从远程的origin的master主分支下载最新的版本到origin/master分支上
`git fetch origin master`
   然后比较本地的master分支和origin/master分支的差别
`git log -p master..origin/master`
   最后进行合并
`git merge origin/master`