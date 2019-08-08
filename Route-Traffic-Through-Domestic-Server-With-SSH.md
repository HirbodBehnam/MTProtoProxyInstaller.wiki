We use SSH everyday to connect to our servers. We can use the SSH to route the MTProto traffic through our domestic server, or simply setup a SOCKS proxy.
## SSH with MTProto
At first install Mtproto on your foreign server. Then login into your domestic server and install `tmux`. Then type `tmux` to launch it. In the tmux, run this command:
```bash
ssh -L local_port:127.0.0.1:remote_port username@ip
```
* `remote_port`: The port on you foreign server that proxy runs on.
* `local_port`: A port that you specify for proxy to accept incoming connections. If unsure, use as same as `remote_port`.
* `username`: The username of you foreign server. For example it could be `root`.
* `ip`: The ip or domain of your foreign server.
Then you will be asked for server password (or maybe before that you should type `yes`). Enter the password. Then you will see the ssh connection established and you can control your foreign server.

Then you reach here, just close the ssh window that is open. You can now use your the local_port and your domestic server ip to connect to your MTProto.

## SOCKS With SSH
Running socks with SSH is even simpler.
Login into your domestic server and install `tmux`. Then type `tmux` to launch it. In the tmux, run this command:
```bash
ssh -D local_port username@ip
```
* `local_port`: A port that you specify for proxy to accept incoming connections.
* `username`: The username of you foreign server. For example it could be `root`.
* `ip`: The ip or domain of your foreign server.
And that's it! You can connect with SOCKS5 via your domestic server IP and localport.



Also do not forget to open your ports in domestic server firewall.