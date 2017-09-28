很多小伙伴不知道如何 终止/重启面板  
这里我给大家介绍一个神器：**Screen**  

面板是通过uwsgi来转发请求的  
并且uwsgi可以实时看到网站请求的数据  
例如这样：

![](http://opj9lh0x4.bkt.clouddn.com/17-9-28/42478107.jpg)

但是一旦我们关闭**终端/ssh**链接之后， 
我们就回不到这个页面了。 

这个时候需要使用**screen**来管理程序的**后台**运行  

关于screen的基本使用可以看这里 [Screen教程](http://www.runoob.com/linux/linux-comm-screen.html)

### 利用screen 来管理sspanel:

* 安装screen

`yum install screen`

* 建立一个screen会话，并命名为 `sspanel`

`screen -S sspanel`

这时，我们就已经在名为sspanel的会话里了， 
就算我们直接关闭ssh连接，程序也会在后台一直跑  

* 假设我们要重新链接上服务器，重启面板

* 恢复到sspanel这个会话中

`screen -r sspanel`

这样就能看到熟悉得uwsgi界面了  
直接ctrl + c 终止程序就能进行其他操作了。  
再次执行：  `uwsgi uwsgi.ini `  
服务就会再次跑起来了


