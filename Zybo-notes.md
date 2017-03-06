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

### Cross compile backend
```
source /media/matzipan/Xilinx/software/SDK/2016.2/settings64.sh
cmake -DCMAKE_TOOLCHAIN_FILE=../crosscompile-zynq.cmake -DROOTFS=/media/matzipan/Xilinx/project/rootfs -DBUILD_GUI=off ..
make
```

### Get a decently sized partition
```
mkdir /simulator
mount -t tmpfs -o size=50m tmpfs /simulator
```

### Toolchain
`arm-xilinx-linux-gnueabi-`


### XMD connect command
```
connect arm hw -cable type xilinx_tcf url TCP:localhost:12345
```