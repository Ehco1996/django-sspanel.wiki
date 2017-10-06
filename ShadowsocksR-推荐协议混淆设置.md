### 协议推荐：
* 协议用auth_chain_a最佳，此时推荐不使用加密（设置为none），混淆随意
* 加密选择：若协议用auth_chain_a，那加密用none（但不代表密码可以不写或两边不匹配）
* 若协议不是auth_aes128_md5或auth_aes128_sha1，那么不能使用rc4加密（可用rc4-md5）。这时加密可以在rc4-md5、salsa20、chacha20-ietf三个里面选择（rc4-md5可换为aes系列，salsa20可换为chacha20或bf-cfb），
* 如果使用SSR还可特别选择rc4-md5-6。

### 混淆推荐：
* 如果QoS在你的地区明显，混淆建议在http_simple与tls1.2_ticket_auth中选择，具体选择可以通过自己的试验得出。
* 如果选择混淆后反而变慢，那么混淆请选择plain。如果你不在乎QoS，但担心你的个人vps能不能持久使用，那么混淆选择plain或tls1.2_ticket_auth，协议选择auth_chain_a或auth_aes128_md5或auth_aes128_sha1
* 如果你用于玩游戏，或对连接延迟有要求的情况下，建议不要使用tls1.2_ticket_auth混淆，用其它混淆或plain
服务端里，http_simple与http_post是相互兼容的，没有使用上的区别
* 如果你在公司，或学校，或某些环境下，发现原版SS协议不可用，建议你启用http_simple、http_post或tls1.2_ticket_auth混淆，同时端口相应使用80或443，通常能解决问题。同时能躲避你所在环境下的网络封锁（如禁止访问网盘禁止上传等等）
* 如果使用tls1.2_ticket_auth混淆或不开启混淆，那么协议最好不要使用origin或verify_sha1
* 如果使用二重代理，一般你只需要考虑越过防火墙的那一段使用混淆或加强协议，除非为了匿名

## 总结
胆子肥可以用： **none - origin - plian**

信玄学可以用： **none/rc4 - auth_chain_a - http_simple**