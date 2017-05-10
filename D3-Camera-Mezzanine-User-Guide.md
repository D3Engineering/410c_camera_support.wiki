
This guide describes the steps to update a DragonBoard 410c to make use of the D3 DesignCore Camera Mezzanine Board + OV5640 Camera Module.  

**Note that the camera is only supported in Linux, NOT in Android**

**Code release 1.0 is performance limited to ~5 fps, and does not support auto-focus.  A performance improvement to ~20 fps and auto-focus support will be available in a forthcoming 1.1 code release.**

# Assembling the System
## Attach the Camera Mezzanine Board to the DragonBoard
![Mezzanine Assembly](images/mezzanine_mating.png)
*  Start by lining up J1 on the Mezzanine Board with J8 on the DragonBoard
* Gently apply pressure to mate J1 and J8.
* The second connector should connect while mating the first connector: J2 on the Mezzanine Board with J9 on the DragonBoard

![Mezzanine Connectors](images/mezzanine_bottom.png)

 
## Attach the OV5640 camera module to the Mezzanine Board.
![Camera Connection](images/camera_connection.png)
* Attach the camera to J3 MIPI CSI-0.
* J3 is the camera connector closest to the power cable.
* Follow the outline on the board, the ribbon cable should point toward the outside edge of the board.
* **Plugging the camera the wrong orientation may cause damage to the camera module.**
* Software modifications may be required to use the other camera port or to use a different image orientation than shown above.
 
# Updating the Software
There are two methods for updating your DragonBoard 410c to use the Camera Mezzanine Board:  Using the pre-built release or building and deploying an image. 

## Using the prebuilt release 

* Download the bootloader for the 16.09 camera mezzanine from here: [Camera Boot Image](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.4.23_1.0/dragonboard410c-boot-linux-20170504-7.img.gz) 
* Download the root file system for the Debian 16.09 release camera mezzanine from here: [Camera Root File System Image](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.4.23_1.0/dragonboard410c-rootfs-debian-jessie-alip-20170504-7.emmc.img.gz) 
 
* Program the boot and rootfs images using fastboot
     * The instructions for flashing system images can be followed from the 96boards User Guide here: [Fastboot Flash Instructions](https://github.com/96boards/documentation/wiki/Dragonboard-410c-Installation-Guide-for-Linux-and-Android#install-android-or-debian-using-fastboot)
     * Hold SW2 of the Camera Mezzanine Board during power on to enter fastboot.  See the image below for switch labeling.
 
![switches](images/switches.png)

* Wait for the device to boot
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)
* Run the demo scripts to see a full screen camera output
     * This script will ask for the linaro user password as media-ctl will run as root
```
/usr/local/share/d3/cam0_gstreamer_example.sh
```

## Building and deploying the boot and rootfs images
* Install the prerequisite tools for compiling the kernel: build-essential device-tree-compiler kmod gcc-aarch64-linux-gnu 
* Download the 96boards 16.09 release components from here: [Debian 16.09 Release](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/)
    * Download the bootloader for 16.09 from here: [16.09 boot image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/boot-linaro-jessie-qcom-snapdragon-arm64-20161006-144.img.gz)
    * Download the rootfs for 16.09 from here:
[16.09 root file system image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.gz)
    * Download the 16.09 ramdisk image from here: [16.09 ramdisk image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/initrd.img-4.4.23-linaro-lt-qcom)
    * Download the boot image tool [skales](https://source.codeaurora.org/quic/kernel/skales/)
* Download the D3 camera mezzanine kernel repository from here: [camera mezzanine kernel](https://github.com/D3Engineering/linux_kernel_qcomlt)
* Build the kernel; it is strongly recommended that KERNEL_VERSION is set to a value different than the linaro 16.09 release to have a different module namespace

```
git clone https://github.com/D3Engineering/linux_kernel_qcomlt.git -b d3/release/ov5640_4.4.23
git clone https://source.codeaurora.org/quic/kernel/skales
mkdir kernel_modules
cd kernel
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export KERNEL_VERSION=4.4.23-camera-lt-qcom
export KERNEL_MODULES_PATH=kernel_modules
make defconfig distro.config
make kernel dtbs Image modules KERNELRELEASE=${KERNEL_VERSION}
make modules_install INSTALL_MOD_PATH=${KERNEL_MODULES_PATH} KERNELRELEASE=${KERNEL_VERSION}
```

* Create the boot image

```
wget http://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/initrd.img-4.4.23-linaro-lt-qcom
skales/dtbTool -o dt.img -s 2048 kernel/arch/arm64/boot/dts/qcom/

sakles/mkbootimg \
--kernel kernel/arch/arm64/boot/Image \    
--ramdisk initrd.img-4.4.23-linaro-lt-qcom \
--dt dt.img \
--pagesize 2048 \
--base 0x80000000 \
--cmdline="root=/dev/disk/by-partlabel/rootfs rw rootwait console=ttyMSM0,115200n8" \
--output dragonboard410c-boot-linux-4.4.23-camera.img
```

* Update rootfs with kernel modules (**these steps require root permissions**).
* **It is important that the kernel modules are updated or the wifi and camera will not function**

```
# Transform the spare image to an ext image
simg2img linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.raw

# resize the image to allow for the new kernel modules
e2fsck -f linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.raw
resize2fs linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.raw 2G

# Mount the ext image and copy the kernel modules to the image
mkdir -p rootfs_ext4/
sudo mount -o loop linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.raw rootfs_ext4/
sudo cp -r modules/lib/* rootfs_ext4/lib/
sudo umount rootfs_ext4/
img2simg linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.raw linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img
```

* Program the boot and rootfs images using fastboot
     * The instructions for flashing system images can be followed from the 96boards User Guide here: [96 Boards flash instructions](https://github.com/96boards/documentation/wiki/Dragonboard-410c-Installation-Guide-for-Linux-and-Android#install-android-or-debian-using-fastboot)
     * Hold SW2 of the Camera Mezzanine Board during power on to enter fastboot.  See the image above for switch labeling.
* Reboot the device into Linux
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)

* Connect the DragonBoard to WiFi
* Install supporting applications: v4l-utils
```
sudo apt-get update
sudo apt-get install v4l-utils
```

* Execute the following scripts to connect the ISP components on the camera
     * This is for 1080p output on /dev/video0 for CSI0 or J3
     * These scripts are available in the release here: [Camera Mezzanine Setup Scripts](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.4.23_1.0/d3-camera-mezzanine-examples-20170504-7.tar.gz)
     * When using the scripts from github they should be installed to /usr/local/share/d3/

```
# Connect CSI0 to ISP0 output
sudo media-ctl -v -d /dev/media0 -l '"msm_csiphy0":1->"msm_csid0":0[1],"msm_csid0":1->"msm_ispif0":0[1],"msm_ispif0":1->"msm_vfe0_rdi0":0[1]'
# Set resolution to 1920x1080
sudo media-ctl -v -d /dev/media0 -V '"ov5640 1-0078":0[fmt:UYVY2X8/1920x1080],"msm_csiphy0":0[fmt:UYVY2X8/1920x1080],"msm_csid0":0[fmt:UYVY2X8/1920x1080],"msm_ispif0":0[fmt:UYVY2X8/1920x1080],"msm_vfe0_rdi0":0[fmt:UYVY2X8/1920x1080]'
```
* Execute application to capture and display images

```
/usr/local/share/d3/cam0_1080_setup.sh
gst-launch-1.0 -v -e v4l2src ! glimagesink
```



