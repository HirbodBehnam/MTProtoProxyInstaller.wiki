This wiki page shows how to patch this script to make it work for Ubuntu.

At first change all `yum` in script to `apt`. Next change `python36` to `python3` and remove the line `yum install epel-release`. Replace `pip3.6` with `pip3`. Then remove all lines that starts with `firewall-cmd`. 

Now you can run the script! However you will get some errors but proxy will be installed and ready to use. Install `jq` after the installation is done.

Also remember to open proxy's port in firewall. Maybe `ufw allow $PORT_NUMBER`?