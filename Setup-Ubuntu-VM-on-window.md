- [Prepare](#prepare)
- [Setup](#setup)
  * [Step 1](#step-1--br---)
  * [Step 2](#step-2--br---)
  * [Step 3](##Step 3)
- [Conclusion](#Conclusion)

# Prepare
* [VMware workstation 12](https://tinhte.vn/threads/download-vmware-workstation-12-pro-full-key-phan-mem-tao-may-ao-tot-nhat-2015.2507243/)
* [Xshell 5](https://www.netsarang.com/products/xsh_overview.html)
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)

# Setup
## Step 1 <br \>
Create new virtual machine using ubuntu 16.04 image. In my case username is vietht and computer name is ubuntu.
After install Open ubuntu vm terminal and install ssh, samba and vim.
````
sudo apt-get update
sudo apt-get install ssh
sudo apt-get install samba
sudo apt-get install vim
````
## Step 2 <br \>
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
## Step 3 <br \>
Now setup samba to sharing file between window and ubuntu vm. Adding new user vietht to samba and setup password for it.
````
vietht@ubuntu:~$ sudo smbpasswd -a vietht
New SMB password:
Retype new SMB password:
Added user vietht.
````
Next open smb.conf and adding new share folder. In this case we will share all vietht folder.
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
Next step is setup mapping network folder in window(10)
![mapdrive](https://lh3.googleusercontent.com/ZuQzTvdOpeYBwBEoj_g41_m8NeeOHVd_TRVyuegksx6sWCQP7O9umXfUfCDXm2LMyfZPwFQuDnaizqF7UaDlvjPyVGrdsBZ1itOe8tRlKqXLBzXevYSXY63haoxkEzXQ2KyYKl7YdNO4eaPzV763TO3DvquTjobg831gXOqjhpkb4ZqgHYHsKOefNToDd1EDNxftPIfWhaD-BDr5MJFrqinJqw8lhv1exMeIwciej83xFTGdNdzfTXGCE3zgSHqOQKRMJ2fQ0TzoSSg_fpg_owzCpEG5vdXLdvwey8wrrPYveSngWgqyll3RG2ofCVoDros3ZhACqI844wISrOz4250PrrsULZfkMe4UeuG5ZTtkMU5VbwAg7OvrVf14meIdHCGhvlMChxsxWQBUFJAxyfrTeVZrraNKHsoIL0N_6mUKw9Wj997PzhoEknFIQntvw9AcTpGgJMg5HvGlRa42C_xeq_Tz_SKxyfEAXtv6qwZizkc12n60hUZJtkJl2wdUoHxEVQlY6y8i4i7gwQ7ITPDYpZS_XYtg3j-BYL7nXIw98ak_aUfYmSD9PmKY1nFvJN8yFEKCQPZAK03VOHkmRHXJVwtzsvoSkWno6f6oxwXOxcA3D_3o=w611-h177-no) <br \>

Click on **Map network drive** and access to ip address of ubuntu vm with folder name is [vietht] in `smb.conf` file

![ipfolder](https://lh3.googleusercontent.com/Ky0TF3LUyEr7-FKbwtqa5EF8uIlDdcwm-wOKxd-D0r8EEaWtpFKtqgFlrig3I8nGMgUlroM9PGYH_zQaOPQwLXWLhKlyHOx5THMrVtRqf6_2cmXi67CrmP9i4lcdHuIOX2EPA50AMnJZtUHmCqemH5wAMIunDNg1P-ygPz_39-DVbmLAXUBubtFQ2uv6zEzyEOvCdcfP9EafxlM1nVJwWBNvZyrHjvm23iPfUGIwyZ52okfG24hA4EGpZWggX3cX59C7R4EOc3kfJ13FuA-gAxvJEo8JpTUbRq-s5VjELBFvp2MXuBcUMOkRazrmC-gjMkPXtevxobmoJFJRv5bSb1ETy4drzX8us_lQqhAAM_t4Ss-fL0-T92hoBhRCovqzpvxQNW_V3PNbdtuK1gc5XeUiBrxoQmB_6m-7QPpo5d6TT-HrknxeFb69eoBeU1qKCQEC3QbPgD-f_JRrO9PWp7wrxRnhucI2eIg02eRuZsGHUHyRQ37xrpgujJ48EAGfVhGyAdtjtu9ajdaFwCzNfRECuh346z20GVZvorO8BglrEiqJ4CjArCS-gmDsWHRa3OFWrV3_20w3mxVu8v_Js-hE8kTumQYgy75_o9tCT2NUMYOb9WFx=w612-h452-no)

Next step is fills samba username and password we create before to credential manage of window. Final we have all vietht user folder in window drive Y. <br \>
![folder](https://lh3.googleusercontent.com/vxRNFRLHp2EP72kz2xON3UUbQ_YUK2oStk2-nVLWg0EdVvA6pjc-VmTabuauAlCZNmkdkHRRoqiz54U2M-JI974XoQeczqoyxT2ADnN_gdEf4XdBsCm2BgRCvRodhhbfdX4K13dpNXQVoFfWX-MwejwTdHLOgOqP6a5qcWz_uDgGbHJ5aGVKEZjxnyiQau_ucPUD1K5zj6y5Xjj2uTf7GvP4E_RdwQvyXqhkXqCvPSRqawea4wFrrjMJUAP-L5U2CwDIxsEioGRqkUBtFDSl4I7mlfPqBYB5mWQkm0eLBQcKaF-5KMDeE2p0tfahVecd41Qs088vLFnYrt3g1b9EoLMlVvXkpboWRGwEMyz1g5d8euDjSiy00qs1RHuhfWKDXHTodL8XNtLYWO0GSCOjsfgZuwehbiNDhibMDOFa5yK0impzbCV4w2k_ID6i4EJLtGTGESX1PwogwDcYb9Pnl-UNEGxtTVWCi-0upx_z_5OjFV1WLvVZcPjkVPs6A16VGEOvOln3dbisVLjf1PAsnlMyMgQuAOWgFwqbf4LUhEXLHEuKpSk7nOmnAYQEURidUWV1RfbduO19B5bVHp4tN2rgoroSOLDjEooNVim8q09-TAb2WjYe=w592-h255-no)

#Conclusion
After setup ssh remote access and samba share folder. We have all right to control ubuntu vm in window without touch to vmware and we can set it run on background
