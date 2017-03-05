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
source /media/matzipan/Xilinx/software/petalinux/settings.sh
source /media/matzipan/Xilinx/software/petalinux/components/yocto/source/arm/environment-setup-cortexa9hf-neon-xilinx-linux-gnueabi 
source /media/matzipan/Xilinx/software/petalinux/components/yocto/source/arm/layers/poky/oe-init-build-env
git clone https://github.com/Digilent/petalinux-bsps.git petalinux-zybo-bsps
# To install a bsp
petalinux-create -t project -s ../petalinux-zybo-bsps/releases/Digilent-Zybo-Linux-BD-v2015.4.bsp
mkdir project-spec && cd project-spec
mkdir hw-description && mkdir configs
cd ..
# To import the hardware configuration, the option should point to the Vivado exported hardware directory
petalinux-config --get-hw-description=/home/matzipan/Work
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



# Build RootFS
 * Always `source /media/matzipan/Xilinx/software/SDK/2016.2/settings64.sh`
 * [Build BusyBox and Dropbear](http://wiki.beyondlogic.org/index.php?title=Cross_Compiling_BusyBox_for_ARM).
Note: for simplification, configure to not use /usr for Busybox.
 * Cross compile zmq: 
```
./configure  --host=arm-xilinx-linux-gnueabi --prefix=/media/matzipan/Xilinx/project/rootfs/ PKG_CONFIG_PATH=/media/matzipan/Xilinx/project/rootfs/lib/pkgconfig CPPFLAGS=-I/media/matzipan/Xilinx/project/rootfs/include LDFLAGS=-L/media/matzipan/Xilinx/project/rootfs/lib

make && make install
```
 * [Build GDB server](https://sourceware.org/gdb/wiki/BuildingCrossGDBandGDBserver) 
 * Copy over `libstdc++.so.*`
