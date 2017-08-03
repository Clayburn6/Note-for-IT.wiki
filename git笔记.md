### 基本操作
        git init // 新建仓库
        git add 文件名 // 把文件添加到索引 (add .)递归添加当前目录下所有文件到索引
        git status // 查看将要提交的信息
        git commit -m "提交记录信息" // 将更改提交到仓库
        
### 版本回退 
每一次的commit都在链表后添加一个结点

        git log // 查看历次的提交信息 使用 --pretty=oneline 简化信息
        git reflog // 查看每一次命令（用于回退到以前版本后在恢复回来）
        git reset --hard HEAD^ // 回到上一个版本 HEAD^^回退到上上版本，HEAD~100回退到上100次版本
        git reset --hard commit_ID  // 回退到指定版本
        
### 撤销修改
        $ git checkout -- 文件名
命令git checkout -- readme.txt意思就是，把readme.txt文件在工作区的修改全部撤销，这里有两种情况：
+ 一种是readme.txt自修改后还没有被放到暂存区，现在，撤销修改就回到和版本库一模一样的状态；

+ 一种是readme.txt已经添加到暂存区后，又作了修改，现在，撤销修改就回到添加到暂存区后的状态。

总之，就是让这个文件回到最近一次git commit或git add时的状态。

用命令`git reset HEAD file`可以把暂存区的修改撤销掉（unstage），重新放回工作区

### git分支
        git checkout -b dev // 等于git branch dev、 git checkout dev 创建并切换分支
        git branch // 查看分支
        // 此时在dev分支上进行一系列操作
        git checkout master // 切换到master分支，发现那一系列操作并没有体现在master上
        git merge dev // 合并指定分支到master，刚才dev上的操作就可以在master上看到
        git branch -d dev // 删除指定分支
        git log --graph --pretty=oneline --abbrev-commit命令可以看到分支合并图。
        // 本次合并要创建一个新的commit，所以加上-m参数，把commit描述写进去
        git merge --no-ff -m "merge with no-ff" dev // 禁用Fast forward
        