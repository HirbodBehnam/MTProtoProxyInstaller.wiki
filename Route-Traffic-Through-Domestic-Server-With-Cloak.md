**THIS TUTORIAL ONLY AND ONLY BYPASSES OUTGOING DPI AND WILL NOT MASK YOUR DOMESTIC SERVER IP**

*Cloak might suffer from poor performance when a lot of people are connected to it. But it completely masks your traffic as HTTPS*
# Why this?
Basically everything is just like [routing with shadowsocks](https://github.com/HirbodBehnam/MTProtoProxyInstaller/wiki/Route-Traffic-Through-Domestic-Server-With-Shadowsocks). But it uses [Cloak](https://github.com/cbeuw/Cloak) to route your traffic.
## Setting up Cloak on Foreign Server
At first install MTProto Proxy server with whatever source you want on your server.

To build and install Golang and build the [Cloak](https://github.com/cbeuw/Cloak) server with `make server`

Then copy the ckserver.json file from example_config folder to build directory. Run the command `./ck-server -u`. I call the printed value `UID` from now on. Run `./ck-server -u` another time. I call this value `Admin UID`. Then edit ckserver.json file in the build directory. Put the `UID` in BypassUID. 

Then run `./ck-server -k`; A string will be printed with a comma(,). I will call the string before the comma `Public Key` and after that the `Private Key`. Edit the ckserver.json file again and enter the `Private Key`.

Keep the file opened. Edit the ProxyBook property and change the port and give it a name related to mtproto proxy; It will be later called `ProxyMethod`. You can add other pairs. Here is a example of ckserver.json: (MTProto proxy is running on port 42942)
```json
{
   "ProxyBook":{
      "mt":"127.0.0.1:42924"
   },
   "BypassUID":[
      "ZxFuLXy7Bgd/hnsLvUTF9g=="
   ],
   "RedirAddr":"204.79.197.200:443",
   "PrivateKey":"iBu/YQp4vK1M2pvO9FdH8hk6bnOkHFFtbK3BkAEub3E=",
   "AdminUID":"u2u8fL1dBatjHm8FChcxGA==",
   "DatabasePath":"userinfo.db"
}
```
You can use this config as your own ckserver.json if you like but it's not recommended.

Fire up `tmux` or `screen` (or whatever you use). Then run this command:
```bash
./ck-server -c ckserver.json -p <CLOAK_PORT>
```
It's recommended to use 443 as CLOAK_PORT.

Open the port in firewall and you are gtg!

## Setting up Cloak on Domestic server Server
Install Golang here as well then build the [Cloak](https://github.com/cbeuw/Cloak) client with `make client`

Copy the ckclient.json file from example_config folder to build directory. Edit the ckclient.json file. Change the UID to to the UID from server. Replace your public key as well. Bump the `NumConn` as well for example I use 32. Do not increase it alot.

Change the ProxyMethod to what you specified in server. For example mine is `mt`.

Change the EncryptionMethod to `aes-gcm` as well. (DO NOT USE PLAIN)

Here is a example config file.
```json
{
   "ProxyMethod":"mt",
   "EncryptionMethod":"aes-gcm",
   "UID":"ZxFuLXy7Bgd/hnsLvUTF9g==",
   "PublicKey":"HYwOTFMuesA1FcutIVwZKxB8Q0eoeP5f+2Tc1kMi+EU=",
   "ServerName":"www.bing.com",
   "NumConn":32,
   "BrowserSig":"chrome"
}
```
Fire up `tmux` or `screen` (or whatever you use). Then run this command:
```bash
./ck-client -c ckclient.json -s <FOREIN_SERVER_IP> -p <CLOAK_PORT> -l <LOCAL_PORT>
```
LOCAL_PORT is the port that you have to assign it in your proxy link.