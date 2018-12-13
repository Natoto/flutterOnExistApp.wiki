我 fork 了别人的代码，然后做了适合自己的修改。现在他的版本有更新，和我的修改不冲突，我想直接 pull 到自己的 fork 版本中，该怎样做？

我只找到了把我 fork 版本的修改 pull 到原版本的方法，但无法把原版本的修改 pull 到我 fork 的版本中。

我使用 github 的经历是这样的：
1. 没有接触 git 直接使用 github

2. 使用 github 是通过 web 和 windows 客户端，不会命令行
 
原谅我只会用命令行，还是给一个使用命令行的方法给需要的人吧。
步骤：
1、配置上游项目地址。即将你 fork 的项目的地址给配置到自己的项目上。比如我 fork 了一个项目，原项目是 wabish/fork-demo.git，我的项目就是 cobish/fork-demo.git。使用以下命令来配置。
➜ git remote add upstream https://github.com/wabish/fork-demo.git

然后可以查看一下配置状况，很好，上游项目的地址已经被加进来了。
➜ git remote -v
origin  git@github.com:cobish/fork-demo.git (fetch)
origin  git@github.com:cobish/fork-demo.git (push)
upstream    https://github.com/wabish/fork-demo.git (fetch)
upstream    https://github.com/wabish/fork-demo.git (push)

2、获取上游项目更新。使用 fetch 命令更新，fetch 后会被存储在一个本地分支 upstream/master 上。
➜ git fetch upstream

3、合并到本地分支。切换到 master 分支，合并 upstream/master 分支。
➜ git merge upstream/master

4、提交推送。根据自己情况提交推送自己项目的代码。
➜ git push origin master