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

### Petalinux

First, export hardware in Vivado. 

```
git clone https://github.com/Digilent/petalinux-bsps.git
mv petalinux-bsps petalinux-zybo-bsps
# To install a bsp
petalinux-create -t project -s ../petalinux-zybo-bsps/releases/Digilent-Zybo-Linux-BD-v2015.4.bsp
# To create a petalinux project
petalinux-create -t project -n zybo --template zynq
# To import the hardware configuration, the option should point to the Vivado exported hardware directory
petalinux-config --get-hw-description=/home/matzipan/Workspace/project/zynq-slam/vivado/vivado.sdk
```