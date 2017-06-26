### Manually:


 - Select your main interface name:  
`route |grep default |awk  ' {print $8} '` or just select it from `ifconfig`

 - Open */etc/network/interfaces*, you'll see something like this:  
```bash
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback
```

 - You need to know your own static ip, gateway ip and net mask.
  
 - Assuming that your main interface name `eth0` (it can also have *en* prefix and be like `enp3s0`) you should change it to this:  
```bash
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback
#  The primary network interface
auto eth0
iface eth0 inet static
        address $ip_addr
        netmask $mask
        gateway $gateway
        dns-nameservers 8.8.8.8
```

 - You also need to change your *resolv.conf* file:  
 `/bin/bash -c "echo 'nameserver 8.8.8.8' > /etc/resolv.conf"`

 - Reboot or restart your interface:  
 ```bash
ifdown --force eth0
ifup --force eth0`
```

## By script: 
 - Run `sudo /home/vagrant/gexstarter/static_ip_helper.rb` and follow instructions