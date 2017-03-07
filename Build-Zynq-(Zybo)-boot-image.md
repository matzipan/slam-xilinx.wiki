* Always consult the Xilinx wiki:
  * http://www.wiki.xilinx.com/Build+kernel
  * http://www.wiki.xilinx.com/Prepare+boot+image
  * http://www.wiki.xilinx.com/Build+FSBL
  * http://www.wiki.xilinx.com/Build+and+Modify+a+Rootfs
  * http://www.wiki.xilinx.com/Build+U-Boot
* [Info on kernel image vs zImage vs uImage](http://stackoverflow.com/questions/22322304/image-vs-zimage-vs-uimage)
* Always `source /media/matzipan/Xilinx/software/SDK/2016.2/settings64.sh` for the `arm-xilinx-linux-gnueabi` GCC toolchain. The `arm-linux-gnueabihf` can be used as a replacement.


# Build U-Boot bootloader
* Use the [Xilinx U-Boot branch](https://github.com/Xilinx/u-boot-xlnx).
* Under Ubuntu you'll need to install the `device-tree-compiler` package.
```
make zynq_zybo_config
make menuconfig
``` 
* In `menuconfig`, enable Boot Media > Support for booting from QSPI flash.

```
export ARCH=arm
export UIMAGE_LOADADDR=0x2080000
export LOADADDR=0x2080000
export CROSS_COMPILE="arm-xilinx-linux-gnueabi-"
make 
```

Because of a bug in the Xilinx tools (it requires that all files have extensions), the `uboot` file, needs to be renamed into `uboot.elf`: 
```
mv uboot uboot.elf
```

# Build Linux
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

Because of a bug in the Xilinx tools (it requires that all files have extensions), the `uImage` file, needs to be renamed into `uImage.bin`: 
```
mv arch/arm/boot/uImage arch/arm/boot/uImage.bin
```

Path for build artefacts should be `arch/arm/boot`.

# Compile device tree
In the Xilinx Linux folder, run: 
```
make ARCH=arm zynq-zybo.dtb
```

Path for build artefact should be `arch/arm/boot/dts/zynq-zybo.dtb`.

# Build RootFS
 * [Build BusyBox and Dropbear](http://wiki.beyondlogic.org/index.php?title=Cross_Compiling_BusyBox_for_ARM).
Note: to make matters simpler, configure BusyBox to not use `/usr`.
 * Cross compile `zmq`:
```
./configure  --host=arm-xilinx-linux-gnueabi --prefix=/media/matzipan/Xilinx/project/rootfs/ PKG_CONFIG_PATH=/media/matzipan/Xilinx/project/rootfs/lib/pkgconfig CPPFLAGS=-I/media/matzipan/Xilinx/project/rootfs/include LDFLAGS=-L/media/matzipan/Xilinx/project/rootfs/lib

make && make install
```
 * [Build GDB server](https://sourceware.org/gdb/wiki/BuildingCrossGDBandGDBserver) 
 * Copy over `libstdc++.so.*`

## Configure `/etc`:
  * Make sure you give execute rights to all scripts. 
  * BusyBox will create a linuxrc symlink in your root folder, pointing to BusyBox itself. This is used as intialization for the `initrd` boot method. As this method uses `initramfs`, please rename this to init.

### `/etc/fstab`
```
LABEL=/		/		    tmpfs	defaults	0 0
none		/proc		proc	defaults	0 0
none		/sys		sysfs	defaults	0 0
none		/tmp		tmpfs	defaults	0 0
none        /app        tmpfs   size=256m   0 0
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

## Build `initrd`

You need to have `<path to u-boot-xlnx>/tools` in your `$PATH` variable: `export PATH=<path to u-boot-xlnx>/tools:$PATH`

### Create ramdisk and allocate size

The `count` value indicates how many blocks with size 1024 to allocate. In this case 18\*1024\*1024 is 18 MB.

```
dd if=/dev/zero of=ramdisk.image bs=1024 count=18432
mke2fs -F ramdisk.image -L "ramdisk" -b 1024 -m 0
tune2fs ramdisk.image -i 0
chmod a+rwx ramdisk.image
```

### Mount and copy rootfs over

The reason why I'm copying rootfs over is because I have built it in a separate directory before this step. However, you can build the rootfs directly in the mounted ramdisk folder.

```
chmod u+rwx ramdisk.image
mkdir tmp_mnt/
sudo mount -o loop ramdisk.image tmp_mnt/
sudo chown matzipan:matzipan tmp_mnt
cp -a /media/matzipan/Xilinx/project/rootfs/* tmp_mnt/
sudo umount tmp_mnt
```

### Build ramdisk
```
gzip ramdisk.image
export PATH=<path to u-boot-xlnx>/tools:$PATH
mkimage -A arm -O linux -T ramdisk -C gzip -d ramdisk.image.gz uramdisk.image.gz
```

# Build the boot binary

Create a file in your SDK project folder called `boot.bif`:
```
//arch = zynq; split = false; format = BIN
the_ROM_image:
{
    [bootloader]/home/matzipan/Workspace/project/zynq-slam/vivado/vivado.sdk/fsbl/Debug/fsbl.elf
    /media/matzipan/Xilinx/project/u-boot-xlnx/u-boot.elf
    [offset=0x100000]/media/matzipan/Xilinx/project/linux-xlnx/arch/arm/boot/uImage.bin
    [offset=0x600000]/media/matzipan/Xilinx/project/linux-xlnx/arch/arm/boot/dts/zynq-zybo.dtb
    [offset=0x620000]/media/matzipan/Xilinx/project/uramdisk.image.gz
}
```

### The GUI way
In Xilinx SDK, select Xilinx Tools > Create Boot Image, and import the `bif` file created above. Select 
an output path and then Create Image. 

### The command line way
```
bootgen -image /home/matzipan/Workspace/project/zynq-slam/vivado/vivado.sdk/linux.bif -arch zynq -o /home/matzipan/Workspace/project/zynq-slam/vivado/vivado.sdk/BOOT.bin -w on
```

# Flash the binary to QSPI flash
The QSPI flash has a size of 16 MB, so make sure your binary fits. 

### The GUI way
Select Xilinx Tools > Program Flash and use the programming tool to upload the above binary to QSPI flash. 

### The command line way
```
./program_flash -f /home/matzipan/Workspace/project/zynq-slam/vivado/vivado.sdk/BOOT.bin -offset 0 -flash_type qspi_single -cable type xilinx_tcf url TCP:localhost:12345 
```