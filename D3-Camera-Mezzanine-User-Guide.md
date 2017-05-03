
This guide explains the steps to update a Dragoboard 410c to make use of the D3 Camera Mezzanine board.  The OV5640 sensor setup and used for this guide.

# Assembling the mezzanine board and dragonboard
## Attach the camera mezzanine board to the dragonboard
![Mezzanine Assembly](images/mezzanine_mating.png)
*  Start by lining up J1 on the mezzanine board with J8 on the dragonboard
* Gently apply pressure to mate J1 and J8.
* The second connector should connect while mating the first connector: J2 on the mezzanine board with J9 on the dragonboard

![Mezzanine Connectors](images/mezzanine_bottom.png)

 
## Attach the OV5640 camera module to the Mezzanine.
![Camera Connection](images/camera_connection.png)
* Attach the camera to J3 MIPI CSI-0.
* J3 is the camera connector closest to the power cable.
* Follow the outline on the board, the ribbon cable should point toward the outside edge of the board.
* Plugging the camera the wrong orientation may cause damage to the camera module.
* Software modifications may be required to use the other camera port or to use a different image orientation than shown above.
 
# Updating the Software
There are two methods for updating your board for the camera mezzanine board.  Use the pre-built release or building and deploying an image. 
 
Follow the instructions on github.com/96boards to flash the emmc with the release
(Picture) Use mezzanine SW2 for reset into fastboot

![switches](images/switches.png)

## Using the prebuilt release 

Download the bootloader for the 16.09 camera mezzanine from D3 Github
Download the rootfs for the Debian 16.09 release camera mezzanine from D3 Github
 
Follow the instructions on github.com/96boards to flash the emmc with the release
(Picture) Use mezzanine SW2 for reset into fastboot
 
Run the demo scripts to see a full screen camera output
 

## Building and deploying the boot and rootfs images
* Install the prerequisite tools for compiling the kernel: build-essential device-tree-compiler kmod gcc-aarch64-linux-gnu 
* Download the 96boards 16.09 release components from here [Debian 16.09 Release](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/)
    * Download the bootloader for 16.09 here [16.09 boot image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/boot-linaro-jessie-qcom-snapdragon-arm64-20161006-144.img.gz)
    * Download the rootfs for 16.09 here 
[16.09 root file system image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.gz)
    * Download the 16.09 ramdisk image [16.09 ramdisk image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/initrd.img-4.4.23-linaro-lt-qcom)
    * Download the boot image tool [skales](https://source.codeaurora.org/quic/kernel/skales/)
* Build the kernel, it is strongly recommended that KERNEL_VERSION is set to a value different than the linaro 16.09 release to have a different module namespace

    `git clone https://github.com/D3Engineering/linux_kernel_qcomlt.git -b d3/release/ov5640_4.4.23
    git clone https://source.codeaurora.org/quic/kernel/skales
    mkdir kernel_modules
    cd kernel
    export ARCH=arm64
    export CROSS_COMPILE=aarch64-linux-gnu-
    export KERNEL_VERSION=4.4.23-camera-lt-qcom
    export KERNEL_MODULES_PATH=kernel_modules
    make defconfig distro.config
    make kernel dtbs Image modules KERNELRELEASE=${KERNEL_VERSION}
    make modules_install INSTALL_MOD_PATH=${KERNEL_MODULES_PATH} KERNELRELEASE=${KERNEL_VERSION}`


    `wget http://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/initrd.img-4.4.23-linaro-lt-qcom`
    `skales/dtbTool -o dt.img -s 2048 kernel/arch/arm64/boot/dts/qcom/`

    `sakles/mkbootimg \`
    `--kernel kernel/arch/arm64/boot/Image \`
    `--ramdisk initrd.img-4.4.23-linaro-lt-qcom\`
    `--dt dt.img \`
    `--pagesize 2048 \`
    `--base 0x80000000 \`
    `--cmdline="root=/dev/disk/by-partlabel/rootfs rw rootwait console=ttyMSM0,115200n8" \`
    `--output dragonboard410c-boot-linux-4.4.23-camera.img`
    



 
* Download the D3 camera mezzanine kernel repository here [camera mezzanine kernel](https://github.com/D3Engineering/linux_kernel_qcomlt)
* 
Download supporting repositories from linaro/Qualcomm
 
Compile Kernel Source
Compile Kernel modules
Build boot image
Update rootfs with kernel modules
Connect the dragonboard to wifi
Build the camera application
- Download the application/scripts for the camera board D3 github
- Compile the test application to drive the display

https://github.com/96boards/documentation/wiki/Dragonboard-410c-Installation-Guide-for-Linux-and-Android#install-android-or-debian-using-fastboot

# Common Problems and Troubleshooting
