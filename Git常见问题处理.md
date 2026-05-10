# 各阶段代码修改回退撤销的操作

> git push origin master 的含义是将本地当前分支的提交推送到名为 origin 的远程仓库的 master 分支上。

## case1

```sh
git checkout -- . 
```

修改了文件内容但没还有提交到暂存区（`git add` ）或提交到仓库区（`git commit`）时撤销当前目录下所有文件的修改

## case2

当完成提交到暂存区（`git add` ）之后，**要将修改回退到工作区**（`workspace`）可以使用git reset HEAD

## case3

当完成提交到仓库区（`git commit` ）之后，查看`git log`

![在这里插入图片描述](image/31a3d026ac8a44c783ee87d03578af43-1778156432950-1.png)

想要撤销掉修改（直接从`repository`到删除），可以使用`commit` 号，比方说回退到 commit 6123…的版本，可输入

```sh
git reset --hard 6123
```

> 注：commit号码不需要输入全部，只要能区分出来即可。

如果还想再修改回前面的版本可以使用`git reflog` 查看之前的版本号，再输入：

```sh
git reset --hard <commit>
```

![在这里插入图片描述](image/9ea159f5ff6542f39888e1eadebbf985-1778156432951-3.png)

## case4

如果已经已经提交到远程仓库 `github`（`git push`）之后还想回退的话，那么第一种办法就是修改成回退的版本代码，然后再做`git add .` 然后 `git commit` 然后 `git push`

第二种方法是，如果检查`git log` 确认前面没有其他人的修改，那么我们先在本地分支上退回到上一版本：

```sh
git reset --hard 6123e
```

![在这里插入图片描述](image/2724c84624e94aa6ae2bcfe070df0933-1778156432951-2.png)

然后使用 `-f` 参数强制push上去，即输入

```sh
git push -f origin master
```

![在这里插入图片描述](image/d9d50b45c5d84be3b6d7393b53712de0-1778156432951-4.png)

可以看到回退成功

# Git推送代码冲突解决实践方案

## 冲突情况一

首先甲和乙同时从远程仓库拉取v1版本的代码，然后乙先修改代码产出v3版本的代码进行提交并且成功，随后甲修改v1版本代码产出v2版本的代码，此时想要提交到`origin/master`,但是远程的最新版本并不是之前的v1了，这里就产生了冲突（红线标识）。

![在这里插入图片描述](image/c664f8fddcf3423e842d8cbdd26bdd87-1778156601052-9.png)

### 举例如下

win这边进行修改[排序算法](https://so.csdn.net/so/search?q=%E6%8E%92%E5%BA%8F%E7%AE%97%E6%B3%95&spm=1001.2101.3001.7020)为从大到小排序

![在这里插入图片描述](image/def5cb9a7c764e8d8ad0114882743a6c-1778156601053-10.png)

然后做`add` 和`commit`操作，但没`push`

![在这里插入图片描述](image/e88cdf7ddd1143bbbc12ac961d087335-1778156601053-11.png)

然后ubuntu这一方做出了如下修改

![在这里插入图片描述](image/85b6848b496042469c8f4ee8411365a8-1778156601053-12.png)

然后ubuntu这边做`add` 、`commit`和`push` 操作

![在这里插入图片描述](image/302343e7dcfc4f85bdb9e77ff813da71-1778156601053-14.png)

此时win这边做`push`操作则会出现冲突

![在这里插入图片描述](image/92b6f3efdfa942918bfb008f52718b0f-1778156601053-13.png)

此时输入`git pull` 会自动帮我们进行合并到本地的`master`分支，然后我们再进行`push`即可

![在这里插入图片描述](image/1c3d8f3d06544708ba9f01a83678b5dd-1778156601053-15.png)

可以看到这是一次`merge`动作，`merge`也就是把ubuntu这一方做出的v3版本和我们做出的v2版本的代码进行合并

![在这里插入图片描述](image/b1352f17848447e5adfca57b8e33810c-1778156601053-16.png)

## 冲突情况二

首先在win这边对README文件进行修改

![在这里插入图片描述](image/bd2ce9dbff2b498fa9007cad41dc2931-1778156601053-17.png)

同时win这边进行 `add`和`commit`操作，但没有`push`

![在这里插入图片描述](image/e2da99696d634b3f9f30621f8f67942a-1778156601053-18.png)

然后ubuntu这边对在README文件相同位置进行修改

![在这里插入图片描述](image/6ef3360dc4044c76a719f187ca4713c1-1778156601053-20.png)

然后win这边再进行`push`操作，出现冲突

![在这里插入图片描述](image/a654b7257ffc41b3b436e76548d50d67-1778156601053-19.png)

然后进行`pull`

![在这里插入图片描述](image/903779baf1214c4c9c93bb2b12e3b80e-1778156601053-22.png)

但是此时由于win修改的位置和pull下来的版本**在同一个位置进行了修改产生了冲突**，不能自动`merge`，要手动解决，此时可以使用`git diff HEAD -- filename`来查看工作区修改的文件和本地仓库区文件的区别，此时冲突的README文件如下

![在这里插入图片描述](image/5d43f8cd521449daa2ad418af13215cd-1778156601053-21.png)

删除<<<<<<<HEAD、======= 、cmmit id并手动合并README文件如下

![](image/2026-05-08_211120_685.png)

然后win这边再做 `add`和`commit`和`push`的操作解决冲突

![在这里插入图片描述](image/98de3680d7554784ba0c9a9f0a604047.png#pic_center)

# Git创建本地分支的应用实践

## 场景

我们希望能够不影响本地master分支的情况下自己单独开发一个功能，等开发完成后再合并到master分支中

## 操作

创建本地分支sortdev，并且切换到该分支上：

```sh
git checkout -b sortdev  
```

![在这里插入图片描述](image/40f01d94dac04bb889da4329db54c433-1778156758313-47.png)

`git branch -vv` 可以查看到本地`master`分支**追踪**的是远程的`origin/master`分支，而 `sortdev`没有追踪任何远程分支，所以此时执行`git pull`拉取代码失败

![在这里插入图片描述](image/d5ebf7d1b31a4fb3ae22aa2887b608c8-1778156758313-49.png)

![](image/be69fbdf-23be-49b3-89bd-6bd2b55890e0.png)

分支开发完毕后，紧接着对本地的main.cpp做修改，注意此时分支在`sortdev`，然后进行`add` 和 `commit`操作提交到本地的 sortdev仓库

![在这里插入图片描述](image/77e420c24be3414d9c7142507059abb3-1778156758313-48.png)

然后我们切换回本地master分支并进行合并

```sh
git merge sortdev
```

![在这里插入图片描述](image/6045b3f186084533afccda71c4472cac-1778156758313-50.png)

然后再进行`git push`即可

![在这里插入图片描述](image/5246b9037a594ed2ba37a8084cb63321-1778156758313-51.png)

如果我们后面不需要sortdev分支，那么进行[删除分支](https://so.csdn.net/so/search?q=%E5%88%A0%E9%99%A4%E5%88%86%E6%94%AF&spm=1001.2101.3001.7020)，若分支没有合并那么无法删除，只用强制删除

```sh
# 普通删除，若分支没有合并那么无法删除
git branch -d sortdev

# 强制删除
git branch -D sortdev
```

![在这里插入图片描述](image/f0c2a1121d604c4f906f3dcbfeaad9bc-1778156758313-53.png)

## 在没有追踪指定远程仓库的分支上进行push修改

![在这里插入图片描述](image/cd5851d08aca4e0a910c87d6f9a941a0-1778156758313-52.png)

最后一个红框，指定远程仓库，表明将本地的sortdev分支的修改推到远程仓库origin的master分支

# Git本地分支合并冲突解决方案

## 冲突情况描述

![在这里插入图片描述](image/142200f1ba73416c8a9708b94768e29e-1778156796264-61.png)

## 实例演示

有两个用户 win 和 ubuntu 进行协作开发

首先win方创建并[切换分支](https://so.csdn.net/so/search?q=%E5%88%87%E6%8D%A2%E5%88%86%E6%94%AF&spm=1001.2101.3001.7020)

![在这里插入图片描述](image/3a41e96ce7d241ab87f3b51bacb59ea0-1778156796264-62.png)

然后win对内容修改

![在这里插入图片描述](image/bb828ec758714afd8037eccb8efc9258-1778156796264-64.png)

然后提交修改进行`add`和`commit`，但还没切换回master 合并

```sh
Administrator@DESKTOP-FN2M7LS MINGW64 /d/cplusplus/00个人笔记/分布式版本控制gitgit实战课程学习资料/git实战课程学习资料/test/HelloWorld (sortdev)
$ git add .

Administrator@DESKTOP-FN2M7LS MINGW64 /d/cplusplus/00个人笔记/分布式版本控制git/git实战课程学习资料/git实战课程学习资料/test/HelloWorld (sortdev)
$ git commit -m "win修改readme，添加222222"
[sortdev 7bac9ce] win修改readme，添加222222
 1 file changed, 1 insertion(+)

```

ubuntu在master修改readme文件与win中相同位置333333，并执行`add`、`commit`和`push`

![在这里插入图片描述](image/b5fcf040d50e47ac980c11c1aae619fd-1778156796264-66.png)

然后win切换回master分支，并进行`pull`操作，然后执行与`sortdev`进行`merge`的操作，发生**冲突**：

![在这里插入图片描述](image/38356952e2fd4b0f8201d6960c88409e-1778156796264-63.png)

手动解决冲突，冲突文件如下

![在这里插入图片描述](image/6921534daa8148f186897c97cfa012a9-1778156796264-65.png)

修改完冲突后就再进行`add` 、`commit` 以及`push`即可

# Git创建远程分支应用

## 创建远程分支

当一期项目工作稳定，为保持稳定性之后就不会再接收 git push，只运行 git pull，此时需创建新远程分支 dev分支，后续开发均在 dev 上进行

如下图选 Create branch

![在这里插入图片描述](image/7013bdd3310a4541b5805065e4328262-1778156662921-37.png)

然后开发者在自己本地拉取更新就会变成追踪`origin/dev`分支

![在这里插入图片描述](image/99f6192e048f4c12a4a464e02ecee3bd-1778156662921-39.png)

![在这里插入图片描述](image/c9aa38041b6a4e41b9e254c074b0f9f1-1778156662921-40.png)

然后再本地创建一个新分支（最好**和远程分支同名**）并**追踪**origin/dev分支

![在这里插入图片描述](image/07f0eb9082f64493a9c4b046979680ec-1778156662921-41.png)

对文件进行修改，并进行提交操作

```sh
# 本地代码分支与远程分支名称不一致
localdev -> origin/dev
git push origin localdev:dev
```

![在这里插入图片描述](image/84de51857949415ca0c454b54d888671-1778156662921-38.png)

切回master分支可以看到代码不变

# Git工作流实践

## 常见分支命名

**远程**仓库的分支：主干分支`master`, 开发分支`dev`，发布分支`release`

**个人**开发分支：特性分支`feature`, 缺陷修改分支`bugfix`， [热更新](https://so.csdn.net/so/search?q=%E7%83%AD%E6%9B%B4%E6%96%B0&spm=1001.2101.3001.7020)分支 `hotfix`

![](image/603ae660-6d0c-4c98-910e-27d7f61c6227.png)

## 一般工作流如下

1.  创建个人本地开发分支： git checkout -b feature/add\_new\_line origin/dev
2.  git pull，保证本地分支和远程分支的最新代码保持同步
3.  在本地分支 feature/add\_new\_line origin/dev 上开发代码
4.  git pull，保证本地分支和远程分支的最新代码保持同步，若出现冲突需解决
5.  个人本地分支推送到远程分支：git push origin feature/add\_new\_line:feature/add\_new\_line，此时在远程代码仓库中，新建了一个名字叫feature/add_new_line的分支
6.  提交个人远程代码分支和目标代码合入分支的MR（merge request），此时根据feature/add_new_line分支与dev分支的代码差异，相关负责人进行CR（code review）
7.  相关负责人提出意见，本地修改相应的代码，推送到对应的远程代码分支上；
8.  代码CR意见处理完，相关负责人进行代码merge，代码修改从 feature/add\_new\_line 合入dev分支完成
9.  删除个人远程代码分支

## 杂项

```sh
# 在远程仓库创建了一个名叫 feature/mydev的分支
git push origin feature/mydev

# 删除了个人推送的远程分支
git push origin :feature/mydev_v1.0
```

## 实例演示

创建个人本地开发分支并切换过去：

创建一个名为feature/add\_new\_line的本地分支，追踪 远程仓库origin的dev分支

![在这里插入图片描述](image/f911880aa1c240438a29eae6fb0786a8-1778156867102-100.png)

然后进行开发修改

![在这里插入图片描述](image/a52cd7f8e77d4e858d4b045f17bcb9e1-1778156867102-101.png)

然后进行提交到远程的个人开发分支上

![在这里插入图片描述](image/5e721d1ece474ee8b1d4ace5f1107f89-1778156867102-104.png)

可以看到github上能看到多出了一个远程分支

![在这里插入图片描述](image/01dbf2e63fcc425c8f17a675e40c01ba-1778156867102-102.png)

然后提交`pull request`

![在这里插入图片描述](image/530cfcdfe27746d2bea8f51095517ef3-1778156867102-105.png)

选择`pull requests`然后点击 `New pull request`

![在这里插入图片描述](image/2b1812b370704b4fa7a19442bc131182-1778156867102-106.png)

选择将`feature/add_new_line` 版本代码合并到 dev 版本的代码，然后点击`Create pull request`

![在这里插入图片描述](image/442185f0df244f0681782623f36425fd-1778156867102-107.png)

点击下方红框

![在这里插入图片描述](image/bce87bfe77bf4884a6f25b72ab901595-1778156867102-103.png)

然后评审者可以选择merge这个pull request

![在这里插入图片描述](image/7f3b8e5276f24e98881cd89aaca05de0-1778156867102-108.png)

然后在dev分支就能看到相应修改后的内容

![在这里插入图片描述](image/baa6d9939627472688d2a0d267a5106c.png#pic_center)