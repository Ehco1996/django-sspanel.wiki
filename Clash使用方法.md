# 客户端下载

## IOS-Shadowrocket

appstore中国区已经下架了，如果有其他区可以自己去购买
如果没有账号可以去淘宝买一个

## 安卓-ClashForAndroid

如果手机上有play store，直接去play store搜索clash for android

没有的话，手动下载安装包：[https://github.com/Kr328/ClashForAndroid/releases](https://github.com/Kr328/ClashForAndroid/releases)

下载地址在Assets下，一般手机下载最新的arm64版本，如果用不了下载universal版本。

## MacOS-ClashX

[https://github.com/yichengchen/clashX/releases](https://github.com/yichengchen/clashX/releases)

下载最新版本的ClashX.dmg并安装即可。

## Windows-Clash for Windows

[https://github.com/Fndroid/clash_for_windows_pkg/releases](https://github.com/Fndroid/clash_for_windows_pkg/releases)

下载最新版本的Clash.for.Windows.Setup.exe并安装即可

# 使用教程

## 一、在网站上复制订阅链接

![](https://gist.github.com/sljeff/2687c5f6dca7cf7a4867306ff170aa0a/raw/82b02f7143f0e8de8adea22acd43486205a987f4/u1.png)

![5](https://user-images.githubusercontent.com/24697284/76173278-1406aa00-61d9-11ea-9dc5-e9368f355f2d.png)
## 二、在客户端粘贴配置

### IOS

打开shadowrocket点右上角的 “+”号

![1](https://user-images.githubusercontent.com/24697284/76173156-b6259280-61d7-11ea-955e-a3f0a3729dab.jpg)

接着点开 “类型” 如下图

![2](https://user-images.githubusercontent.com/24697284/76173157-b887ec80-61d7-11ea-9e75-3a4ed1c165b5.jpg)

接着在类型找到 “ subscribe (订阅) ” 如下图

![3](https://user-images.githubusercontent.com/24697284/76173158-ba51b000-61d7-11ea-801b-2bcb80303759.jpg)

将刚才复制的网址写到url里

![4](https://user-images.githubusercontent.com/24697284/76173160-bc1b7380-61d7-11ea-8de5-58d5eb0651c0.jpg)

最后打开开关就能用了

### Android

打开Clash For Android

1. 点击配置
2. 新配置
3. 从URL导入
4. 随便写一个名字，**粘贴订阅链接到URL里**，右上角保存
5. 在配置中选中刚刚添加的配置
6. 点击灰色的「点此启动」

### Windows

打开Clash for Windows

#### 导入新配置，选中开启

![](https://gist.github.com/sljeff/2687c5f6dca7cf7a4867306ff170aa0a/raw/82b02f7143f0e8de8adea22acd43486205a987f4/u3.png)

#### 检查系统代理，需要打开

![](https://gist.github.com/sljeff/2687c5f6dca7cf7a4867306ff170aa0a/raw/82b02f7143f0e8de8adea22acd43486205a987f4/u4.png)

> Windows用户请注意，UWP应用（包括edge）默认都不会走系统代理的，可以去Clash首页尝试配置一下UWP lookback，把需要的app勾上，但是不一定会生效，或者生效了下次又不生效了等奇怪情况，所以不建议用edge做主力浏览器。