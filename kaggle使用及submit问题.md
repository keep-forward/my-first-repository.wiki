# 1、问题：
    提交submission.csv总是提示"Initializing upload: submission.csv"?
# 2、解决方案
## 2.1 搜索原因
    最近kaggle好像搞了个API接口，不能直接提交预测后的csv文件了
## 2.2 解决步骤
（1）你要从kaggle上下载一个API Token，用以标识你的身份，下载路径：登录kaggle之后， My Account->API->Create New API Token,
下载一个kaggle.json文件，放在"C:\Users\Administrator\.kaggle"这个路径下。
（2）问题扩展：如果"C:\Users\Administrator"路径下没有.kaggle这个文件夹，首先确认是否安装kaggle库了，如果没有，就使用pip install kaggle进行安装，安装之后在环境中输入任意一个kaggle命令（例如获取比赛列表kaggle competitions list），就会提示“Could not find kaggle.json.Make sure it`s located in C:\Users\Administrator\.kaggle.”,然后再刷新该目录，就会出现.kaggle这个文件夹了。
（3）将下载好的kaggle.json文件放到"C:\Users\Administrator\.kaggle"这个路径下。
（4）使用命令行提交，kaggle competitions submit -c house-prices-advanced-regression-techniques -f submission.csv -m "Message"
# 注意：
关于这个submission.csv的存放位置，一定要放在Administrator下，一定要放在Administrator下,一定要放在Administrator下,重要的事情说三遍！！！否则会报"FileNotFoundError"的错误。