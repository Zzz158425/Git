

# Git 常见使用指令

## 1.git基本仓库概念

![git基本仓库概念](image/git basic conception.png)

## 2.Git初始化

```sh
# 在当前目录新建一个 Git 代码库，初始化仓库。在当前目录下生成一个隐藏文件夹 .git，不能修改 .git 下的任何东西 
$ git init 

# 新建一个目录，将其初始化为 Git 代码库 
$ git init [project-name] 

# 下载一个项目和它的整个代码历史 
$ git clone [url] 

#在根目录下新建一个 md 文件，并往文件里面填写内容 
echo 'yuyuyuyuyuyuyu' >> yuyu.md
```

## 3.Git配置

```sh
# 显示当前的 Git 配置 
$ git config --list 

# 编辑 Git 配置文件 
$ git config -e [--global] 

# 设置提交代码时的用户信息 
$ git config [--global] user.name "[name]" 
$ git config [--global] user.email "[email address]"
```

## 4.增加/删除文件

```sh
# 查看文件的状态
$ git status

#添加制定目录、文件到暂存区，包括子目录
$ git add dir/file
$ git add file1 file2 ....

#添加当前目录的所有文件到暂存区
$ git add .
$ git add -A
$ git add --all

#添加每个变化前，都会要求确认
#对于同一个文件的多出变化，可以实现分次提交，提交单个文件
$ git add -filename

#删除工作区文件，并且将这次删除放入暂存区
$ git rm file1 file2

#停止追踪指定文件，但该文件会保留在工作区
$ git rm --cached file

#改名文件，并且将这个改名放入暂存区
$ git mv [file-original] [file-renamed]
```

## 5.代码提交本地仓库

```sh
#将文件从暂存区提交到仓库
git commit -m "提交说明"
git commit [file1] [file2] -m "提交说明"

#如果不写说明提交，会进入 vi 编辑器，没有写提交说明，是提交不成功的
git commit #需要使用 vi 输入内容

#如果是一个已经暂存过的文件，可以快速提交，如果是未追踪的文件，那么命令将不生效
#相当于 git add 和 git commit -m 的组合
git commit -a -m "提交说明"

#提交时显示所有 diff 信息
git commit -v

#使用一次新的 commit 代替上一次提交
#如果代码没有任何新变化，则用来改写上一次commit提交信息
git commit --amend -m "提交说明"

#重做上一次 commit,并包括制定文件的新变化
git commit --amend [file1] [file2] .....
```

## 6.标签

```sh
# 列出所有 tag
$ git tag

# 新建一个 tag 在当前 commit
$ git tag [tag]

# 新建一个 tag 在指定 commit
$ git tag [tag] [commit]

# 删除本地 tag
$ git tag -d [tag]

# 删除远程 tag
$ git push origin :refs/tags/[tagName]

# 查看 tag 信息
$ git show [tag]

# 提交指定 tag
$ git push [remote] [tag]

# 提交所有 tag
$ git push [remote] --tags

# 新建一个分支，指向某个 tag
$ git checkout -b [branch] [tag]
```

## 7.查看信息

```sh
# 显示有变更的文件
$ git status

# 显示当前分支的版本历史
$ git log

# 显示 commit 历史，以及每次 commit 发生变更的文件
$ git log --stat

# 搜索提交历史，根据关键词
$ git log -S [keyword]

# 显示某个 commit 之后的所有变动，每个 commit 占据一行
$ git log [tag] HEAD --pretty=format:%s

# 显示某个 commit 之后的所有变动，其"提交说明"必须符合搜索条件
$ git log [tag] HEAD --grep feature

# 显示某个文件的版本历史，包括文件改名
$ git log --follow [file]
$ git whatchanged [file]

# 显示指定文件相关的每一次 diff
$ git log -p [file]

# 显示过去 5 次提交
$ git log -5 --pretty --oneline

# 显示所有提交过的用户，按提交次数排序
$ git shortlog -sn

# 显示指定文件是什么人在什么时间修改过
$ git blame [file]

# 显示暂存区和工作区的差异
$ git diff

# 显示暂存区和上一个 commit 的差异
$ git diff --cached [file]

# 显示工作区与当前分支最新 commit之间的差异
$ git diff HEAD

# 显示两次提交之间的差异
$ git diff [first-branch]...[second-branch]
git diff c265262 de4845b // 查看两个版本之间的不同 

# 显示今天你写了多少行代码
$ git diff --shortstat "@{0 day ago}"

# 显示某次提交的元数据和内容变化
$ git show [commit]

# 显示某次提交发生变化的文件
$ git show --name-only [commit]

# 显示某次提交时，某个文件的内容
$ git show [commit]:[filename]

# 显示当前分支的最近几次提交
$ git reflog
```

![](image/Git basic conception1.png)

## 8.远程同步

```sh
# 克隆远程仓库的代码到本地
git clone [远程仓库地址]
//git克隆默认会使用远程仓库的项目名字，也可以自己指定。需要是使用以下命令：
git clone [远程仓库地址] [本地项目名]

# 下载远程仓库的所有变动
$ git fetch [remote]

# 显示所有远程仓库
$ git remote -v

# 显示某个远程仓库的信息
$ git remote show [remote]

# 增加一个新的远程仓库，并命名
$ git remote add [shortname] [url]

# 取回远程仓库的变化，并与本地分支合并
$ git pull [remote] [branch]

# 上传本地指定分支到远程仓库
$ git push [remote] [branch]

# 强行推送当前分支到远程仓库，即使有冲突
$ git push [remote] --force
$ git -f push [remote]

# 推送所有分支到远程仓库
$ git push [remote] --all
```

## 9.分支

```sh
#列出所有本地分支
git branch

#列出所有远程分支
git branch -r

#列出所有本地分支和远程分支
git branch -a

#查看分支详情，包括分支指向的commitid及提交信息
git branch -v

#新建一个分支，但依然停留在当前分支
git branch [branch-name]

#重命名分支
git branch -m <branch-name> newname

#新建一个分支，并切换到该分支
git checkout -b [branch]

#新建一个分支，指向指定commit
git branch [branch] [commit]

#新建一个分支，与指定的远程分支建立追踪关系
git branch --track [branch] [remote-branch]

#切换到指定分支，并更新工作区
git checkout [branch-name]

#切换到上一个分支
git checkout -

#建立追踪关系，在现有分支与指定的远程分支之间
git branch --set-upstream [branch] [remote-branch]

#合并其他分支内容到当前分支
git merge [branch]

#选择一个commit,合并进当前分支
git cherry-pick [commit]

#删除分支
git branch -d [branch-name] #删除一个干净的分支(即相对当前分支而言该分支没有新的提交记录)
git branch -D [branch-name] #强制删除一个分支，该分支有没有合并到当前分支的提交记录 

#删除远程分支
git push origin --delete [branch-name]
git branch -dr [remote/branch]
```

