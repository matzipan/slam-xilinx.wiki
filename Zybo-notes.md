Allocated IP address: 144.32.175.214

```
ifconfig eth0 144.32.175.214
```

### To fix library loading problems on the Zybo

```
ln -s /lib/ld-linux.so.3 /lib/ld-linux-armhf.so.3
```

### To transfer via FTP

```
ftp -n 
open 144.32.175.214
user root
put test.elf
```

### To reset in XSDB

```
connect -port 12345
targets 4
rst -srst
```