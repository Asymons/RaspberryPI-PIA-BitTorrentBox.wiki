#RaspberryPI Private Internet Access BitTorrent Box Guide

###SSH Capabilities

+ Run the SSH.sh script on the PI or copy and paste its contents
+ Enable SSH on the PI (Depending on the version, some require one to press Advanced Options/Settings and then Enable)
+ Find local IP on your network by running `sudo ifconfig` and looking for the ip that's boxed in this picture:
![](https://i.gyazo.com/3a50dba8f27f7b110ebed4f4f6132a31.png) 

    (IP addresses can vary on the local network so look for the one next to inet addr)
+ If your separate machine is Linux/Mac generally you'll be able to ssh into it through commands. For Windows users, to SSH into the PI, you need to install Putty (https://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)
+ After all these steps above are followed, you can now SSH into the PI through the local ip and connecting to it over port 22. 

###VPN Enabled

+ Run the OpenVPN.sh script on the PI or copy and paste its contents into the PI through SSH (or manually copy on PI)
+ Run the command `sudo nano /etc/openvpn/login.conf` and put in your username on the first line and password on the second line. Example in the repository.
+ Now, for the specific server you want to use for the VPN, let's use CA Toronto.ovpn for example, you need to modify a few lines and edit the name.
+ First run `sudo mv CA\ Toronto.ovpn CA-Toronto.ovpn` to eliminate spaces (some people had issues). 
+ Then run `sudo nano CA-Toronto.ovpn`
+ As described in the CA-Toronto.ovpn file within the repository, lines with ca ca.crt , auth-user-pass, and crl-verify crl.pem where modified as followed:

`ca /etc/openvpn/ca.crt`

`auth-user-pass /etc/openvpn/login.conf`

`crl-verify /etc/openvpn/crl.pem`

+ Now run `sudo openvpn --config /etc/openvpn/Germany.ovpn` and look for the Initialization message to see if it worked. If so, then so far no errors. Then press CRTL + C to exit out of the connection.
+ Now type the command `sudo nano /etc/resolv.conf` and delete all the contents but include these two lines.

`nameserver 209.222.18.222`

`nameserver 209.222.18.218`

(These are the PIA dns servers, if not using PIA, try the google dns (8.8.8.8 and 8.8.8.4) )

+ Since on reboot the resolv.conf is overwritten, we'll protect that by running the command

 `chattr +i /etc/resolv.conf`

+ To make OpenVPN work on startup and auto-connect, run `sudo nano /etc/default/openvpn` and add the server you want to connect to as followed:

`AUTOSTART=“CA-Toronto”`

+ Finally you can check if the VPN is connected running this command and checking the IP

`wget http://ipecho.net/plain -O - -q ; echo`


###BitTorrent Box

+ Run the Deluge.sh script on the PI or copy and paste its contents into the PI through SSH (or manually copy on PI)
+ Once inside the file, add a new line in this format `username:password:level` for example, you could do `pi:raspberry:10` however, it's recommended that you change the password to something less expected. 
+ Now run the command `sudo deluge-console` and enter the following:

`config -s allow_remote True`

`config allow_remote`

`exit`

+ Then kill the process and run deluge again.

`sudo pkill deluged`

`deluged`

+ Now on a separate computer that has Deluge installed (http://dev.deluge-torrent.org/wiki/Download) press CTRL + P (or open Preferences) go to interface, and then disable Classic Mode. 
+ Now reboot deluge and type in your PI's local IP, the username and password set in the file earlier and keep the port the same (unless that's been modified previously). 
+ Now you should be able to connect to your PI and download files in a normal safer way. 