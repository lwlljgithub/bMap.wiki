如果输入$ git push origin master

    提示出错信息：error:failed to push som refs to .......

    解决办法如下：

    1、先输入$ git pull origin master //先把远程服务器github上面的文件拉下来

    2、再输入$ git push origin master

    3、如果出现报错 fatal: Couldn't find remote ref master或者fatal: 'origin' does not appear to be a git repository以及fatal: Could not read from remote repository.

    4、则需要重新输入$ git remote add origin git@github.com:djqiang/gitdemo.git
--------------------- 
作者：dengjianqiang2011 
来源：CSDN 
原文：https://blog.csdn.net/dengjianqiang2011/article/details/9260435 
版权声明：本文为博主原创文章，转载请附上博文链接！
