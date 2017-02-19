# Prepare
* [VMware workstation 12](https://tinhte.vn/threads/download-vmware-workstation-12-pro-full-key-phan-mem-tao-may-ao-tot-nhat-2015.2507243/)
* [Xshell 5](https://www.netsarang.com/products/xsh_overview.html)
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)

# Step by Step
## Step 1 <br \>
Create new virtual machine using ubuntu 16.04 image.
## Step 2 <br \>
Open ubuntu vm terminal and install ssh and samba
````
sudo apt-get update
sudo apt-get install ssh
sudo apt-get install samba
````
Get ip address of ubuntu vm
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
local ip address of ubuntu vm is 192.168.110.130. Now open Xshell and ssh to this address