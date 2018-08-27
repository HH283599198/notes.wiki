### 在当前目录新建一个Git代码库
> $git init  
### 新建一个目录，将其初始化为Git代码库
> $ git init [project-name]
### 下载一个项目和它的整个代码历史
> $ git clone [url]
### 显示当前的Git配置
> $ git config --list3
### 显示有变更的文件
>$ git status
### 显示当前分支的版本历史
>$ git log
### 编辑Git配置文件
> $ git config -e [--global]
### 设置提交代码时的用户信息
> $ git config [--global] user.name "[name]"
> $ git config [--global] user.email "[email address]"
### 添加指定文件到暂存区
> $ git add [file1] [file2] ...
### 添加指定目录到暂存区，包括子目录
> $ git add [dir]
### 添加当前目录的所有文件到暂存区
> $ git add .
### 删除工作区文件，并且将这次删除放入暂存区
> $ git rm [file1] [file2] ...
### 停止追踪指定文件，但该文件会保留在工作区
> $ git rm --cached [file]
### 改名文件，并且将这个改名放入暂存区
> $ git mv [file-original] [file-renamed]
### 提交暂存区到仓库区
> $ git commit -m [message]
### 提交暂存区的指定文件到仓库区
> $ git commit [file1] [file2] ... -m [message]
### 提交工作区自上次commit之后的变化，直接到仓库区
>$ git commit -a
### 提交时显示所有diff信息
>$ git commit -v
### 使用一次新的commit，替代上一次提交 如果代码没有任何新变化，则用来改写上一次commit的提交信息
>$ git commit --amend -m [message]
### 重做上一次commit，并包括指定文件的新变化
>$ git commit --amend [file1] [file2] ...


### 取回远程仓库的变化，并与本地分支合并
>$ git pull [remote] [branch]
### 上传本地指定分支到远程仓库
>$ git push [remote] [branch]
### 显示暂存区和工作区的代码差异
>$ git diff
### 从本地master拉取代码更新当前分支：branch 一般为master
>$ git rebase [branch]

### 重置暂存区与工作区，与上一次commit保持一致
>$ git reset --hard


## 分支
### 列出所有本地分支
>$ git branch
### 列出所有本地分支和远程分支
>$ git branch -a
### 新建一个分支，但依然停留在当前分支
>$ git branch [branch-name]
### 新建一个分支，并切换到该分支
>$ git checkout -b [branch]
### 切换到指定分支，并更新工作区
>$ git checkout [branch-name]
### 删除分支
>$ git branch -d [branch-name]


