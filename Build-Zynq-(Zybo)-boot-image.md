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

Because of a bug in the Xilinx tools (it requires that all files have extensions), the `u-boot` file, needs to be renamed into `u-boot.elf`: 
```
mv u-boot u-boot.elf
```

## If you need a bigger ramdisk size

By default, u-boot is hardcoded to a maximum compressed ramdisk size (.image.gz) of 5.87 MB. The patch below describes how to increase the this limit. After the change, rebuilt u-boot.

```
diff --git a/include/configs/zynq-common.h b/include/configs/zynq-common.h
index 204b1ba..71c643f 100644
--- a/include/configs/zynq-common.h
+++ b/include/configs/zynq-common.h
@@ -214,7 +214,7 @@
        "loadbootenv_addr=0x2000000\0" \
        "kernel_size=0x500000\0"        \
        "devicetree_size=0x20000\0"     \
-       "ramdisk_size=0x5E0000\0"       \
+       "ramdisk_size=0x895440\0"      \
        "boot_size=0xF00000\0"  \
        "fdt_high=0x20000000\0" \
        "initrd_high=0x20000000\0"      \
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

## If you need a bigger ramdisk size

By default, linux allocates a maximum initrd size of only a few MB (not sure how many but not enough for my usecase). The patch below changes the device tree bootargs so that linux allocates more space for the initrd. After the change, rebuild the device tree.

```
diff --git a/arch/arm/boot/dts/zynq-zybo.dts b/arch/arm/boot/dts/zynq-zybo.dts
index 655a033..0f6e98f 100644
--- a/arch/arm/boot/dts/zynq-zybo.dts
+++ b/arch/arm/boot/dts/zynq-zybo.dts
@@ -31,7 +31,7 @@
        };
 
        chosen {
-               bootargs = "";
+               bootargs = "ramdisk_size=24576";
                stdout-path = "serial0:115200n8";
        };
```

# Build RootFS

## Prepare ramdisk

Download the [ramdisk provided by Xilinx for arm](http://www.wiki.xilinx.com/Build+and+Modify+a+Rootfs).

In case the image is not big enough to hold all the files you need, resize it: 

```
e2fsck -f arm_ramdisk.image
resize2fs arm_ramdisk.image <new size in bytes>
```

### Mount ramdisk

The reason why I'm copying rootfs over is because I have built it in a separate directory before this step. However, you can build the rootfs directly in the mounted ramdisk folder.

```
chmod u+rwx arm_ramdisk.image
mkdir tmp_mnt/
sudo mount -o loop arm_ramdisk.image tmp_mnt/
```

## Add the files you need to rootfs
 * Cross compile `zmq`:
```
./configure  --host=arm-xilinx-linux-gnueabi --prefix=/media/matzipan/Xilinx/project/rootfs/ PKG_CONFIG_PATH=/media/matzipan/Xilinx/project/rootfs/lib/pkgconfig CPPFLAGS=-I/media/matzipan/Xilinx/project/rootfs/include LDFLAGS=-L/media/matzipan/Xilinx/project/rootfs/lib

make && make install
```
 * Copy over `libstdc++.so.*`

Add the following line to `/etc/fstab`:
```
none        /app        tmpfs   size=256m   0 
```

Add the follwing line in `/etc/init.d/rcS`:
```
echo "++ Configure static IP 144.32.175.214"
ifconfig eth0 down
ifconfig eth0 144.32.175.214 up
```

## Unmount and build initrd

You need to have `<path to u-boot-xlnx>/tools` in your `$PATH` variable: `export PATH=<path to u-boot-xlnx>/tools:$PATH`

```
sudo umount tmp_mnt
gzip arm_ramdisk.image
export PATH=<path to u-boot-xlnx>/tools:$PATH
mkimage -A arm -O linux -T ramdisk -C gzip -d arm_ramdisk.image.gz uarm_ramdisk.image.gz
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
    [offset=0x620000]/media/matzipan/Xilinx/project/uarm_ramdisk.image.gz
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