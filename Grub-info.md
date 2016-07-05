### Edit grub parameters while booting
 - In grub menu press `e`   
!![grub](https://github.com/metallica127/wiki/blob/master/grub.png)  

 - In editor find line with `quiet splash`  
 ![grub-edit-line](https://github.com/metallica127/wiki/blob/master/grub-edit-line.jpg)  

 - Replace this two words with `xforcevesa nomodeset` and press ***CTRL+X***


### Edit grub parameters on host
 - Open */etc/default/grub* and find line `GRUB_CMDLINE_LINUX_DEFAULT='quiet splash'`. 
 - Replace value in quotes to `xforcevesa nomodeset`.
 - Run `sudo update-grub`