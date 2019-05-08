初次进行机器学习实战项目，使用的开发工具是pycharm，项目中使用到了xgboost训练模型，首先想到的导入方法是：
File->settings->prject->Project Interpreter,点击右侧“+”，搜索“xgboost”,然后Install Package进行安装，但是报如下错误：

You are using pip version 10.0.1, however version 19.1 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.

但是在命令提示符窗口已经将pip的version更新为19.1，仍然报这个错误。

然后在网上搜索解决方法，总结出来下面方法成功安装：
下载xgboost的whl文件,xgboost-0.82-cp37-cp37m-win32.whl,根据自己安装的python版本选择对应的文件，
下载地址：https://www.lfd.uci.edu/~gohlke/pythonlibs/#xgboost
然后将whl文件放在安装的Anaconda3的Scripts目录下，使用pip install xgboost-0.82-cp37-cp37m-win32.whl，进行安装，几十秒即可安装成功。

最后使用import xgboost进行验证是否安装成功，不报错即成功。

注意：
(1)提是scipy和numpy这两个库已成功安装，否则import xgboost时会报“拒绝访问的错误”。
(2)将pycharm的interpreter切换到Anaconda下的python.exe，才可以使用python已安装的package。



