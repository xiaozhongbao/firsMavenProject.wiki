首先在github上建立自己的repository
2.在本地电脑上建立一个目录，目录名随便取；
3.在新建的目录里执行git clone 你的github repository地址；完成后会在你的电脑上生成一个目录名AAA（和repository名字一样的）
4.用idea建立一个工程并把它存到AAA
5.接下来的命令是
git add --all;（如果idea帮你自动添加到了.git里就省略）
git commit -m '内容随便写'
git push origin master
成功推送
6.建立自己的功能分支在本地
git checkout -b xzhb-feature-hello;
git pull origin master;
git add . ;把所有变化的文件添加进git
git commit -m '';
git push -u origin xzhb-feature-hello;在远端建立新分支并追踪本地的同名分支；
另一种方法把本地仓库推送到远程仓库
1.在本地执行git init；
2.git add -a;
3.git commit -m "information"
4.重要的一步，添加远程仓库地址 git remote add master git@github.com:xiaozhongbao/firsMavenProject.git
5.执行推送 git push -u master yourbranch;


