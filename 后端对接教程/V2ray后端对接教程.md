> 本篇教程采用docker来对接，但是如果你不愿意用，原理都是相通的

目前面板支持**2种后端节点**

* V2ray vmess  https://github.com/Ehco1996/v2scar
* V2ray relay (中转节点)  https://github.com/v2ray/v2ray-core

## Shadowsocsks

目前面板只支持我写的python版本的ss，地址：https://github.com/Ehco1996/aioshadowsocks

1. 在面板后台添加一个类型为ss的节点

<img width="2180" alt="ss-1" src="https://user-images.githubusercontent.com/24697284/74079140-3f796600-4a6e-11ea-8903-636e36ff7537.png">

2. 填写好对应配置后点开 对接按钮（小火箭图标）

<img width="1938" alt="ss2" src="https://user-images.githubusercontent.com/24697284/74079160-8b2c0f80-4a6e-11ea-849b-eeba2acd0da7.png">

3. 复制好 对应的 **对接地址（注意这个地址不能暴露给其他人）**

<img width="1508" alt="WeChat09fa1c92806eab355222c04002572756" src="https://user-images.githubusercontent.com/24697284/74079185-e6f69880-4a6e-11ea-8a40-fe8f856754eb.png">

4. 克隆或下载aioshadowsocks
  + `git clone https://github.com/Ehco1996/aioshadowsocks.git`
  + 编辑 `docker-compose.yml` 并将对接地址复制到文件的 `SS_API_ENDPOINT`字段

  比如：

``` yml
version: '3'

services:
  ss:
    container_name : aioshadowsocks
    image: ehco1996/aioshadowsocks:runtime
    network_mode: host
    restart: always
    environment:
      SS_API_ENDPOINT: "http://127.0.0.1:8000/api/user_ss_config/1/?token=youowntoken"
      SS_LOG_LEVEL: "info"
      SS_SYNC_TIME: 60
      SS_GRPC_HOST: "127.0.0.1"
      SS_GRPC_PORT: 5000
    logging:
      driver: "json-file"
      options:
          max-size: "100k"
    volumes:

      - .:/src/aioshadowsocks

    working_dir: /src/aioshadowsocks
    command: python server.py
```

  5. 启动ss程序 `docker-compose up`

对接完成了，更多参数和配置详情请点进[项目](https://github.com/Ehco1996/aioshadowsocks)里看

## V2ray

目前面板通过我写的golang版本的 `side car` 程序来完成流量和用户的管理，地址：https://github.com/Ehco1996/v2scar

1. 在面板添加v2ray节点

2. 点开对接按钮 对接按钮

<img width="1336" alt="vmess1" src="https://user-images.githubusercontent.com/24697284/74079343-0db5ce80-4a71-11ea-9f61-58811771748b.png">

3. 克隆或下载 v2scar
  + `git clone https://github.com/Ehco1996/v2scar.git`
  + 编辑 `docker-compose.yml` 并将**对接地址**复制到文件的 `V2SCAR_API_ENDPOINT`字段 , **Vmess 配置地址** 复制到v2ray的启动命令处

 如：

``` yml
version: '3'

services:
  v2ray:
    image: v2fly/v2fly-core:latest
    container_name: v2ray
    restart: always
    volumes:

      - ./v2ray-config.json:/etc/v2ray/config.json

    ports:

      - "10086:10086"

    # 复制启动地址
    command: ["v2ray","-config=http://127.0.0.1:8000/api/vmess_server_config/2/?token=youowntoken"]

  v2scar:
    container_name : v2scar
    image: ehco1996/v2scar
    restart: always
    depends_on:

      - v2ray

    links:

      - v2ray

    environment:
      V2SCAR_SYNC_TIME: 60
      # 复制对接地址
      V2SCAR_API_ENDPOINT: "http://127.0.0.1:8000/api/user_vmess_config/2/?token=youowntoken"
      V2SCAR_GRPC_ENDPOINT: "v2ray:8080"
```

  4. 启动v2ray程序 `docker-compose up`

对接完成了，更多参数和配置详情请点进[项目](https://github.com/Ehco1996/v2scar)里看

## V2ray 中转

> 套娃警告 我们采用v2ray自带的 `dokodemo-door` 协议来中转流量

在配置vmess节点时，如果配置了 `relay_host`  `relay_port` 时，会自动开启中转配置

<img width="1894" alt="relay1" src="https://user-images.githubusercontent.com/24697284/74079410-1a86f200-4a72-11ea-9cf2-abb93b21a85a.png">

<img width="1466" alt="relay2" src="https://user-images.githubusercontent.com/24697284/74079422-40ac9200-4a72-11ea-8957-6759701593da.png">

1. 在落地机器上按照v2ray节点的教程去配置

2. 在中转机器上，只需要启动v2ray 并把配置地址指向 **Relay 配置地址**

3. 启动中转机器的v2ray程序后 流量会从 中转机:relay_port 转向落地机的:port

**需要注意的是，如果你的中转机器本身是一台NAT机，那么你需要配置 `relay_offset_port` 字段**

**这种 情况下，流量会从 relay_host:relay_offse_port 转发到 落地机的:port**
