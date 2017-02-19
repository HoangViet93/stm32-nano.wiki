# Prepare
* [VMware workstation 12](https://tinhte.vn/threads/download-vmware-workstation-12-pro-full-key-phan-mem-tao-may-ao-tot-nhat-2015.2507243/)
* [Xshell 5](https://www.netsarang.com/products/xsh_overview.html)
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)

# Setup
## Step 1 <br \>
Create new virtual machine using ubuntu 16.04 image. In my case username is vietht and computer name is ubuntu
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
![xshell](https://lh3.googleusercontent.com/pjtSjfUWyFOv9omnd9dCPfTsW_ssW91oHhYHTB3-4SDonVTgVbAMNsCeiaUZyDkpAhYGe4fLoiXujyi_nbRxyfAK7Jewmn8PhcRDQbkiiqFo3MwHpieAg8fu43A725I4NMuuEqaD6FLLdigg_yu0Fh9pJdwkUZ0RRHM4HpfUlK0a_l7EeLmq7k3S4QbatF-jm-N1v5nkNXoOdHZOn7ycF-4W230zW2lr0K1tZB06CeN4fHMhrAA9bYl-CVK1osXzuBE3tpkLQa7V81dfSr9vW2vnOmJLvCWooxxaK3MPVCKhbHDTZwAP-bIQCbtd0IrBhzuJz7fkhKW9eVnIdcEyOTGcRx_aSGbdIGuZd17Rwp81_ncutb5T8qspikyhvJfCgUmKv78nIOgyGCd4MI3p692SzfzXoAMbmNPvkhvYrH7lKcExlPC7CFn2gDpykLLhL-sPXh__X9RrKKWO0aYvUI8KFWGD_H8BZHP6zQjeJcGOBAEttgF41bNe76Ke3ANNb7Bhx2UWq6c9G0ejT8o_89PRn89lZNomgHl9gGFm8zVbiCd6o1hYNadsnA38toZuEvs_JHUshfBt0W9Y6_j9VazGftx8kiD8oCSbEBpHL2D08THVsGOy=w1235-h672-no)