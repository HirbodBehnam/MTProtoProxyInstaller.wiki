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
## Setting Up Domestic Server
