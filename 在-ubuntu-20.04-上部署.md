## 前置条件
- 域名 一个。可以在 https://freenom.com 上申请一个免费域名。怎么操作，怎么避免踩坑，请自行 Google。
- 具备公网 IP 的主机一台。该主机的操作系统必须是 ubuntu 20.04 或以上。可以自行购置。

## 安装 nginx 和 mysql
```
apt update -y
apt upgrade -y
apt install -y nginx-extras mysql-server libmysqlclient-dev python3 python-is-python3 git
pip3 install virtualenv
```
