**THIS TUTORIAL ONLY AND ONLY BYPASSES OUTGOING DPI AND WILL NOT MASK YOUR DOMESTIC SERVER IP**
# Why this?
So in Iran if you tunnel your proxy with `iptables` (plain route) your servers(Both) will be blocked. So if you obfuscated the routed traffic you will have higher chances to resist blocking. Here is a small diagram how it used to work and will work with Shadowsocks:

Without Shadowsocks:
```
Client -(MTProto Traffic)-> Domestic Server -(MTProto Traffic)-> Firewall (DPI and other stuff) -(MTProto Traffic)-> Foreign Server -> Telegram Servers
```
As you can see, traffic passed through Firewall is MTProto packets and can be easily identifies even with random padding. 
More info [here](https://github.com/TelegramMessenger/MTProxy/issues/290)

What happens with shadowsocks?
```
Client -(MTProto Traffic)-> Domestic Server -(Shadowsocks Obfuscated Traffic)-> Firewall (DPI and other stuff) -(Shadowsocks Obfuscated Traffic)-> Foreign Server -(MTProto Traffic)-> Telegram Servers
```
Also you can improve shadowsocks security with using plugins. (I will explain later)

So how to setup with shit? Here we go:
## Setting Up Foreign Server
Foreign server is piece of cake; Just use one of my scripts and install MTProto Proxy on your server.

Then use [teddysun](https://github.com/teddysun/shadowsocks_install/tree/master)'s script to install Shadowsocks server on your foreign server. For sake of you I'm going to write a little about installing shadowsocks.

If your are using Ubuntu/Debian use this: 

`wget https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-libev-debian.sh && bash shadowsocks-libev-debian.sh`

If your are using Centos use this: 

`wget https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-libev.sh && bash shadowsocks-libev.sh`

Now configure proxy with me:

* Set password to whatever you want.
* Better set the port to 443 or 80 especially if you want to configure a plugin later.
* For ciphers, if you want fast speed use `chacha20`, for best security choose `aes-256-cfb` or `xchacha20-ietf-poly1305`. It might be a good idea to choose `chacha20` if you want to use a plugin later.

### Plugins
For plugins I have already tested [Cloak](https://github.com/cbeuw/Cloak) and [V2Ray](https://github.com/shadowsocks/v2ray-plugin) and they are working very well in my computer. [Simple obfs](https://github.com/shadowsocks/simple-obfs) is depricated and therefore should not be used. 

Plugins makes your traffic look like HTTPS(Somehow) at the cost of speed
## Setting Up Domestic Server 
