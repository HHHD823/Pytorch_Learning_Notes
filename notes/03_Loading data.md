# PyTorch加载数据初认识
## 如何读取数据主要涉及两个类————Dataset、Dataloader
### 关于Dataset
![img.png](../assets/img03_1.png)
*Dataset:"告诉我们总共多少个数据集"——知道神经网络训练需要迭代几次*

-数据的组织形式一般有三类

1.label是文件夹名，文件夹里是数据

2.label和数据分别存放在不同文件夹

3.数据的文件名就是label

**需要打开jupyter。方法：打开pycharm，打开anaconda终端，激活pytorch_clear环境，输入python C:\Users\27940\jupyter_launcher.py**