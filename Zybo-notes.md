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

## Configure `/etc`:
  *MAKE SURE TO GIVE EXECUTE RIGHTS TO ALL SCRIPTS*
### `/etc/fstab`
```
LABEL=/		/		tmpfs	defaults	0 0
none		/dev/pts	devpts	gid=5,mode=620	0 0
none		/proc		proc	defaults	0 0
none		/sys		sysfs	defaults	0 0
none		/tmp		tmpfs	defaults	0 0
```
### `/etc/inittab`

```
::sysinit:/etc/init.d/rcS

# /bin/ash
# 
# Start an askfirst shell on the serial ports

ttyPS0::respawn:-/bin/ash

# What to do when restarting the init process

::restart:/sbin/init

# What to do before rebooting

::shutdown:/etc/init.d/rcK
```
### `/etc/dhcp/update.sh`
```
#!/bin/sh

# udhcpc script edited by Tim Riker <Tim@Rikers.org>

[ -z "$1" ] && echo "Error: should be called from udhcpc" && exit 1

RESOLV_CONF="/etc/resolv.conf"
[ -n "$broadcast" ] && BROADCAST="broadcast $broadcast"
[ -n "$subnet" ] && NETMASK="netmask $subnet"

case "$1" in
	deconfig)
		grep -q -v ip= /proc/cmdline
		if [ $? -eq 0 ]; then
			/sbin/ifconfig $interface up
		fi
		grep -q -v nfsroot= /proc/cmdline
		if [ $? -eq 0 ]; then
			/sbin/ifconfig $interface 0.0.0.0
		fi
		if [ -x /usr/sbin/avahi-autoipd ]; then
			/usr/sbin/avahi-autoipd -k $interface
		fi
		;;

	leasefail|nak)
		if [ -x /usr/sbin/avahi-autoipd ]; then
			/usr/sbin/avahi-autoipd -wD $interface --no-chroot
		fi
		;;

	renew|bound)
		if [ -x /usr/sbin/avahi-autoipd ]; then
			/usr/sbin/avahi-autoipd -k $interface
		fi
		/sbin/ifconfig $interface $ip $BROADCAST $NETMASK

		if [ -n "$router" ] ; then
			echo "deleting routers"
			while route del default gw 0.0.0.0 dev $interface ; do
				:
			done

			for i in $router ; do
				route add default gw $i dev $interface
			done
		fi
		;;
esac

exit 0
```
### `/etc/init.d/rcS`
```
#!/bin/sh

echo "Starting rcS..."

echo "++ Mounting filesystem"
hostname "zybo-rts"

echo "++ Mounting filesystem"
mount -a

echo "++ Setting up mdev"
echo /sbin/mdev > /proc/sys/kernel/hotplug
mdev -s

echo "++ Setting up pts"
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts

echo "++ Configure static IP 144.32.175.214"
ifconfig eth0 down
ifconfig eth0 144.32.175.214 up
udhcpc -b -s /etc/dhcp/update.sh

echo "++ Starting telnet daemon"
telnetd -l /bin/sh

echo "++ Starting http daemon"
httpd -h /var/www

echo "++ Starting ftp daemon"
tcpsvd 0:21 ftpd ftpd -w /&

echo "++ Starting dropbear (ssh) daemon"
dropbear

echo "++ Exporting LEDs & SWs"
for i in 0 1 2 3; 
do
	sw=$(($i+252));
	led=$(($i+244));
	echo $sw > /sys/class/gpio/export;
	echo $led > /sys/class/gpio/export;
	echo out > /sys/class/gpio/gpio$led/direction;
done;

export PATH=$PATH:/usr/local/bin

echo "rcS Complete"
```
### `/etc/init.d/rcK`
```
#!/bin/sh

echo "Starting rcK..."

echo "  ++ Unmounting filesystem"
umount -a -r

echo "rcK Complete"
```
### `/etc/passwd` (password `root`)
```
root:$1$qC.CEbjC$SVJyqm.IG.gkElhaeM.FD0:0:0:root:/app:/bin/sh
```
### `/etc/dropbear/dropbear_dss_host_key`
### `/etc/dropbear/dropbear_rsa_host_key`
### `/etc/profile`
```
export PS1="\e[0;31m>\e[m "

if [ ! -z ${SSH_TTY} ]; then
   export PATH=/sbin:/usr/sbin:/bin:/usr/bin
fi
```
## Build U-Boot bootloader
* Use the [Xilinx U-Boot branch](https://github.com/Xilinx/u-boot-xlnx).

## Build Linux
* Use the [Xilinx Linux branch](https://github.com/Xilinx/linux-xlnx), it has extra drivers and functions which haven't been merged in mainline. 
```
export PATH=<path to u-boot-xlnx>/tools:$PATH
export ARCH=arm
export UIMAGE_LOADADDR=0x2080000
export LOADADDR=0x2080000
export CROSS_COMPILE="arm-xilinx-linux-gnueabi-"
make xilinx_zynq_defconfig
make uImage
```