# [Release v1.1.1 Linux Kernel v4.9](https://github.com/D3Engineering/410c_camera_support/releases/tag/D3%2FRELEASE%2FOV5640_QCOMLT_4.9_1.1.1)
**This guide is support release v1.1.1 Linux Kernel v4.9.**


This guide describes the steps to update a DragonBoard 410c to make use of the D3 DesignCore Camera Mezzanine Board + OV5640 Camera Module.  

**Note that the camera is only supported in Linux, NOT in Android**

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

* Download the bootloader for the 17.04 camera mezzanine from here: [Camera Boot Image](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.9_1.1.1/dragonboard410c-boot-linux-20170630-13.img.gz) 
* Download the root file system for the Debian 17.04 release camera mezzanine from here: [Camera Root File System Image](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.9_1.1.1/dragonboard410c-rootfs-debian-stretch-alip-20170630-13.emmc.img.gz) 
 
* Program the boot and rootfs images using fastboot
     * The instructions for flashing system images can be followed from the 96boards User Guide here: [Fastboot Flash Instructions](https://github.com/96boards/documentation/wiki/Dragonboard-410c-Installation-Guide-for-Linux-and-Android#install-android-or-debian-using-fastboot)
     * Hold SW2 of the Camera Mezzanine Board during power on to enter fastboot.  See the image below for switch labeling.
 
![switches](images/switches.png)

* Wait for the device to boot
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)
* Run the demo scripts to see a full screen camera output
     * This script will ask for the linaro user password as media-ctl will run as root
```bash
/usr/local/share/d3/cam0_gles_capture_example.sh
```

## Building and deploying the boot and rootfs images
* Install the prerequisite tools for compiling the kernel: build-essential device-tree-compiler kmod 
* Download the GNU ARM64 Compiler from here: [gcc-aarch64-linux-6.3.1](http://releases.linaro.org/components/toolchain/binaries/6.3-2017.02/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.02-x86_64_aarch64-linux-gnu.tar.xz)
* Download the 96boards 16.09 release components from here: [Debian 17.04 Release](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/17.04/)
    * Download the bootloader for 17.04 from here: [17.04 boot image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/17.04/boot-linaro-stretch-qcom-snapdragon-arm64-20170510-233.img.gz)
    * Download the rootfs for 17.04 from here:
[17.04 root file system image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/17.04/linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.gz)
    * Download the 17.04 ramdisk image from here: [17.04 ramdisk image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/17.04/initrd.img-4.9.27-linaro-lt-qcom)
    * Download the boot image tool [skales](https://source.codeaurora.org/quic/kernel/skales/)
* Download the D3 camera mezzanine kernel repository from here: [camera mezzanine kernel](https://github.com/D3Engineering/linux_kernel_qcomlt)
* Build the kernel; it is strongly recommended that KERNEL_VERSION is set to a value different than the linaro 17.04 release to have a different module namespace

```bash
git clone https://github.com/D3Engineering/linux_kernel_qcomlt.git -b d3/release/ov5640_4.9.27
git clone https://source.codeaurora.org/quic/kernel/skales
mkdir kernel_modules
cd kernel
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export KERNEL_VERSION=4.9.27-camera-lt-qcom
export KERNEL_MODULES_PATH=kernel_modules
make defconfig distro.config
make kernel dtbs Image modules KERNELRELEASE=${KERNEL_VERSION}
make modules_install INSTALL_MOD_PATH=${KERNEL_MODULES_PATH} KERNELRELEASE=${KERNEL_VERSION}
```

* Create the boot image

```bash
wget https://builds.96boards.org/releases/dragonboard410c/linaro/debian/17.04/initrd.img-4.9.27-linaro-lt-qcom
skales/dtbTool -o dt.img -s 2048 kernel/arch/arm64/boot/dts/qcom/

sakles/mkbootimg \
--kernel kernel/arch/arm64/boot/Image \    
--ramdisk initrd.img-4.9.27-linaro-lt-qcom \
--dt dt.img \
--pagesize 2048 \
--base 0x80000000 \
--cmdline="root=/dev/disk/by-partlabel/rootfs rw rootwait console=ttyMSM0,115200n8" \
--output dragonboard410c-boot-linux-4.9.27-camera.img
```

* Update rootfs with kernel modules (**these steps require root permissions**).
* **It is important that the kernel modules are updated or the wifi and camera will not function**

```bash
# Transform the spare image to an ext image
simg2img linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.raw

# resize the image to allow for the new kernel modules
e2fsck -f linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.raw
resize2fs linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.raw 3G

# Mount the ext image and copy the kernel modules to the image
mkdir -p rootfs_ext4/
sudo mount -o loop linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.img.raw rootfs_ext4/
sudo cp -r modules/lib/* rootfs_ext4/lib/
sudo umount rootfs_ext4/
img2simg linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img.raw linaro-stretch-alip-qcom-snapdragon-arm64-20170510-233.img
```

* Program the boot and rootfs images using fastboot
     * The instructions for flashing system images can be followed from the 96boards User Guide here: [96 Boards flash instructions](https://github.com/96boards/documentation/wiki/Dragonboard-410c-Installation-Guide-for-Linux-and-Android#install-android-or-debian-using-fastboot)
     * Hold SW2 of the Camera Mezzanine Board during power on to enter fastboot.  See the image above for switch labeling.
* Reboot the device into Linux
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)

* Connect the DragonBoard to WiFi
* Install supporting applications: v4l-utils
```bash
sudo apt-get update
sudo apt-get install v4l-utils
```

* Execute the following scripts to connect the ISP components on the camera
     * This is for 1080p NV12M output on /dev/video3 for CSI0 or J3
     * The NV12 or 420 format on /dev/video3 can be transformed to RGB more quickly than the UYVY 422 format with gstreamer.
     * These scripts are available in the release here: [Camera Mezzanine Setup Scripts](https://github.com/D3Engineering/410c_camera_support/releases/download/D3%2FRELEASE%2FOV5640_QCOMLT_4.9_1.1.1/d3-camera-mezzanine-examples-20170630-13.tar.gz)

```bash
#!/bin/bash
set +x
# Connect CSI0 to ISP0 output
sudo media-ctl -d /dev/media1 -l '"msm_csiphy0":1->"msm_csid0":0[1],"msm_csid0":1->"msm_ispif0":0[1],"msm_ispif0":1->"msm_vfe0_pix":0[1]'
# Set resolution to 1920x1080
sudo media-ctl -d /dev/media1 -V '"ov5640 1-0078":0[fmt:UYVY8_2X8/1920x1080 field:none],"msm_csiphy0":0[fmt:UYVY8_2X8/1920x1080 field:none],"msm_csid0":0[fmt:UYVY8_2X8/1920x1080 field:none],"msm_ispif0":0[fmt:UYVY8_2X8/1920x1080 field:none],"msm_vfe0_pix":0[fmt:YUYV8_1_5X8/1920x1080 field:none]'
```
* Execute GStreamer application to capture and display images

```bash
gst-launch-1.0 -d /dev/video3 -e v4l2src ! glimagesink &
```

* Alternatively use the proved OpenGLES capture example to display images
* More details on the use of the OpegGLES capture example application are described here: [OpenGLES Capture Example User Guide](opengles-capture-example-user-guide)
```
./capture -d /dev/video3 -s /dev/v4l-subdev10
```
* NV12 format can be configured for faster gstreamer display using vfe0_pix pipeline on /dev/video3.
     * The script [cam0_nv12_1080_setup.sh](https://github.com/D3Engineering/410c_camera_support/blob/master/bin/cam0_nv12_1080_setup.sh) will setup the camera pipeline for NV12 format.
     * If the pipeline was previously set for UYVY format then the entity connections must be reset first using the [cam_reset_links.sh](https://github.com/D3Engineering/410c_camera_support/blob/master/bin/cam_reset_links.sh) script.
* UYVY format is also supported for gstreamer but not the opengles capture application.
     * The script [cam0_uyvy_1080_setup.sh](https://github.com/D3Engineering/410c_camera_support/blob/master/bin/cam0_uyvy_1080_setup.sh) configures the camera pipeline for UYVY format.
     * If the pipeline was previously set for NV12 format then the entity connections must be reset first using the [cam_reset_links.sh]

* The [cam0_gstreamer_example.sh](https://github.com/D3Engineering/410c_camera_support/blob/master/bin/cam0_gstreamer_example.sh) script performs the reset and configures the device for UYVY before running GStreamer based capture on /dev/video0.
* The [cam0_gles_capture_example.sh](https://github.com/D3Engineering/410c_camera_support/blob/master/bin/cam0_gles_capture_example.sh) script performs the reset and configures the device for NV12 before running the OpenGLES based capture on /dev/video3.


