## 前置条件
- 域名 一个。可以在 https://freenom.com 上申请一个免费域名。至于怎么操作，怎么避免踩坑，请自行 Google。
- 具备公网 IP 的主机一台。该主机的操作系统必须是 ubuntu 20.04 或以上。可自行购置。

## 安装 nginx 和 mysql
```bash
apt update -y
apt upgrade -y
apt install -y nginx-extras mysql-server libmysqlclient-dev python3 python-is-python3 git
pip3 install virtualenv
```

## 获取 TLS 证书
从 [https://letsencrypt.org/](https://letsencrypt.org/) 网站取得 TLS 证书，把它放入 `/djsspanel` 文件夹内，证书文件名 `full_chained_cert.pem`, 私钥文件名 `private_key.pem`。

```bash


/myproject_cert/full_chained_cert.pem
/myproject_cert/private_key.pem;
```
