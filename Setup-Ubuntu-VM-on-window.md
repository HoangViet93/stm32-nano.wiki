- [Prepare](#prepare)
- [Setup](#setup)
  * [Step 1](#step-1)
  * [Step 2](#step-2)
  * [Step 3](#step-3)
- [Conclusion](#conclusion)

# Prepare
* [VMware workstation 12](https://tinhte.vn/threads/download-vmware-workstation-12-pro-full-key-phan-mem-tao-may-ao-tot-nhat-2015.2507243/)
* [Xshell 5](https://www.netsarang.com/products/xsh_overview.html)
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)

# Setup
## Step 1 
Create new virtual machine using ubuntu 16.04 image. In my case username is vietht and computer name is ubuntu.
After install Open ubuntu vm terminal and install ssh, samba and vim.
````
sudo apt-get update
sudo apt-get install ssh
sudo apt-get install samba
sudo apt-get install vim
````
## Step 2 
In this step we will setup remote access to ubuntu vm through ssh. Get ip address of ubuntu vm
````
vietht@ubuntu:~$ ifconfig
ens33     Link encap:Ethernet  HWaddr 00:0c:29:bd:43:11  
          inet addr:192.168.110.130  Bcast:192.168.110.255  Mask:255.255.255.0
          inet6 addr: fe80::3c95:ce73:154d:26fc/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:4674 errors:0 dropped:0 overruns:0 frame:0
          TX packets:1904 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:6301769 (6.3 MB)  TX bytes:129500 (129.5 KB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:273 errors:0 dropped:0 overruns:0 frame:0
          TX packets:273 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:21996 (21.9 KB)  TX bytes:21996 (21.9 KB)
````
local ip address of ubuntu vm is 192.168.110.130. Now open Xshell and ssh to this address with vietht is username.
````
ssh vietht@192.168.110.130
````
## Step 3 
Now setup samba to sharing file between window and ubuntu vm. Adding new user vietht to samba and setup password for it.
````
vietht@ubuntu:~$ sudo smbpasswd -a vietht
New SMB password:
Retype new SMB password:
Added user vietht.
````
Next open `smb.conf` and adding new share folder. In this case we will share all vietht folder.
````
sudo vim /etc/samba/smb.conf
````
adding these line to end of file
````
[vietht]
path = /home/vietht
browseable = yes
read only = no
````
Now restart samba daemon
````
service smbd restart
````
Next step is setup mapping network folder in window(10) Click on **Map network drive** <br \>

[[images/mapdrive.png]] 

and access to ip address of ubuntu vm with folder name is `[vietht]` in `smb.conf` file

[[images/address.png]] <br \>

Next step is fills samba username and password we create before to credential manage of window. Final we have all vietht user folder in window drive Y. 

[[images/foldertree.png]] <br \>

#Conclusion
After setup ssh remote access and samba share folder. We have all right to control ubuntu vm in window without touch to vmware and we can set it run on background.