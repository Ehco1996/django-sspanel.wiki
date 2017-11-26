
## 可以开启debug模式来帮助我们定位错误

首先编辑 `django-sspanel/simple_setting_product.py`

**将DEBUG这个选项改为True**

`DEBUG = True`

重启服务器之后，  
再次访问出错的页面  
会看到类似这样的debuge**窗口**： 

![](http://opj9lh0x4.bkt.clouddn.com/17-10-23/29634962.jpg)

**这个出错是因为我访问了一个不存在的节点**
下方是程序的路由图

如果开启debug之后，并没有出现这样的界面，  
那就说明程序没有出错，  
应该是其他配置出现了问题
例如：

* 防火墙
* 安全组
* 。。。