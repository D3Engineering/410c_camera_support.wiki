# [Release v1.0 Kernel v4.4](https://github.com/D3Engineering/410c_camera_support/releases/tag/D3%2FRELEASE%2FOV5640_QCOMLT_4.4.23_1.0)

**This documentation is for release 1.0 supporting Linux kernel version 4.4.**

# [User Guide](#users-guide)
# [Driver Code Organization](#kernel-driver-organization)
# [Adding a Second Sensor](#d3-camera-mezzanine-secondary-sensor)
# [Troubleshooting](#d3-camera-mezzanine-expected-output-and-troubleshooting)

# User's Guide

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
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](#D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)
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
* Examine the kernel boot log and V4L2 media entities to see if they match the expected output: [Troubleshooting](#D3-Camera-Mezzanine-Expected-Output-and-Troubleshooting)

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
# Kernel Driver Organization

## Device Tree
* The OV5640 camera connection to the Qualcomm ISP is described by the kernel file ['arch/arm64/boot/dts/qcom/d3-camera-mezzanine.dtsi'](https://github.com/D3Engineering/linux_kernel_qcomlt/blob/d3/release/ov5640_4.4.23/arch/arm64/boot/dts/qcom/d3-camera-mezzanine.dtsi).
* The camera subsystem driver, alias camss, is listed in the beginning with two physical ports.
     * Each port defined must be attached to a valid sensor in order for the subsystem to complete the bind operation.
     * The board is only shipped with one sensor, so the second port is disabled in the released code tree.
* The camera sensors, ov5640, are assigned in the second section assigned to BLSP 6.
     * The first sensor on J3 is physically using the Camera Control Interface port or CCI.
          * The CCI driver in development by Linaro does not act as a full I2C driver for this release.
          * The ov5640 driver includes a hack along with a flag in the device tree to indicate that the CCI port should be used instead of BLSP6.
          * The device tree boolean flag 'qcom,use_cci' should be set for the J3 port to indicate the CCI connection.
     * The port also includes two flags for default horizontal and vertical flip settings: 'ovti,vflip' and 'ovti,hflip'.
          * By default the vertical flip is set. This is the correct orientation for a vertically oriented board with the sensor on top and folded over.
          * The sensor orientations can be changed by modifying these flags.
          * Instructions to modify the flags can be found here: [Sensor Flip Flags](##option-1---modifying-the-device-tree)

## OV5640 Driver
* The OV5640 driver can be found in the kernel file ['drivers/media/i2c/ov5640.c'](https://github.com/D3Engineering/linux_kernel_qcomlt/blob/d3/release/ov5640_4.4.23/drivers/media/i2c/ov5640.c).
     * This driver contains modifications specific to the current MSM camera subsystem.
     * The driver supports 1080p@30 fps resolution and outputs VYUV 422 8-bit.
     * The following V4L2 subdevice controls are supported
          * V4L2_CID_SATURATION
          * V4L2_CID_AUTO_WHITE_BALANCE
          * V4L2_CID_AUTOGAIN
          * V4L2_CID_EXPOSURE_AUTO
          * V4L2_CID_TEST_PATTERN
          * V4L2_CID_HFLIP
          * V4L2_CID_VFLIP

## QCom Camera Subsystem
* The camera subsystem driver code is located in the kernel folder ['drivers/media/platform/qcom'](https://github.com/D3Engineering/linux_kernel_qcomlt/blob/d3/release/ov5640_4.4.23/drivers/media/platform/qcom).
* The MSM camera driver subsystem is under development by Linaro.
* It is composed of the following components:
     * CCI - camera control interface, an I2C port for sensor communication.
     * CSIPHY->CSID->ISPIF - dual ISP interfaces for MIPI CSI2 camera capture.
     * VFE - Three configurable outputs from the ISP for different resolutions and color formats.  For Kernel 4.4 this is in bypass.

# D3 Camera Mezzanine Expected Output and Troubleshooting
## Expected output from successful boot
The application media-ctl can be used to determine if the ov5640 was successfully configured.
* Run lsmod to get a list of the loaded modules.
```
$ lsmod
Module                  Size  Used by
joydev                 11727  0
bnep                   18397  2
venus                  64810  0
videobuf2_dma_sg       11848  1 venus
v4l2_mem2mem           15875  1 venus
wcn36xx                70557  0
```

* Examine the kernel log for ov5640 driver setup
```
## Nominal camera output after boot from kernel 4.4 release 1.0
$ dmesg | grep ov5640
[    3.878778] ov5640 1-0078: ov5640_probe: Enter, i2c addr = 0x78
[    3.885253] ov5640 1-0078: Enable HIGH
[    3.885476] ov5640 1-0078: Reset LOW
[    3.889065] ov5640 1-0078: could not power up OV5640
[    8.223590] ov5640 1-0078: ov5640_probe: Enter, i2c addr = 0x78
[    8.223930] ov5640 1-0078: Enable HIGH
[    8.223946] ov5640 1-0078: Reset LOW
[    8.230002] ov5640 1-0078: s_power 1
[    8.243494] ov5640 1-0078: Enable LOW
[    8.245510] ov5640 1-0078: Reset High
[    8.391337] ov5640 1-0078: OV5640 detected at address 0x78
[    8.392814] ov5640 1-0078: s_power 0
[    8.395786] ov5640 1-0078: ov5640_entity_init_cfg: Enter
[   12.433576] ov5640 1-0078: ov5640_entity_init_cfg: Enter
```

* Run the media-ctl command below to get a print out of the connected media devices.  Look for the entity: ov5640 1-0078, and that it should be connected to csiphy0 when the camera is installed in J3.
```
## Nominal media entity setup after boot from kernel 4.4 release 1.0
$ sudo media-ctl -d /dev/media0 -p
Media controller API version 0.1.0

Media device information
------------------------
driver          qcom-camss
model           Qualcomm Camera Subsystem
serial
bus info
hw revision     0x0
driver version  0.0.0

Device topology
- entity 1: msm_csiphy0 (2 pads, 3 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev0
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "ov5640 1-0078":0 [ENABLED,IMMUTABLE]
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_csid0":0 []
                -> "msm_csid1":0 []

- entity 2: msm_csiphy1 (2 pads, 2 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev1
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_csid0":0 []
                -> "msm_csid1":0 []

- entity 3: msm_csid0 (2 pads, 4 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev2
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_csiphy0":1 []
                <- "msm_csiphy1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_ispif0":0 []
                -> "msm_ispif1":0 []

- entity 4: msm_csid1 (2 pads, 4 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev3
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_csiphy0":1 []
                <- "msm_csiphy1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_ispif0":0 []
                -> "msm_ispif1":0 []

- entity 5: msm_ispif0 (2 pads, 5 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev4
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_csid0":1 []
                <- "msm_csid1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_vfe0_rdi0":0 []
                -> "msm_vfe0_rdi1":0 []
                -> "msm_vfe0_rdi2":0 []

- entity 6: msm_ispif1 (2 pads, 5 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev5
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_csid0":1 []
                <- "msm_csid1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_vfe0_rdi0":0 []
                -> "msm_vfe0_rdi1":0 []
                -> "msm_vfe0_rdi2":0 []

- entity 7: msm_vfe0_rdi0 (2 pads, 3 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev6
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_vfe0_video0":0 [ENABLED,IMMUTABLE]

- entity 8: msm_vfe0_video0 (1 pad, 1 link)
            type Node subtype V4L flags 0
            device node name /dev/video0
        pad0: Sink
                <- "msm_vfe0_rdi0":1 [ENABLED,IMMUTABLE]

- entity 9: msm_vfe0_rdi1 (2 pads, 3 links)
            type V4L2 subdev subtype Unknown flags 0
            device node name /dev/v4l-subdev7
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_vfe0_video1":0 [ENABLED,IMMUTABLE]

- entity 10: msm_vfe0_video1 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video1
        pad0: Sink
                <- "msm_vfe0_rdi1":1 [ENABLED,IMMUTABLE]

- entity 11: msm_vfe0_rdi2 (2 pads, 3 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev8
        pad0: Sink
                [fmt:UYVY2X8/1920x1080 field:none]
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                [fmt:UYVY2X8/1920x1080 field:none]
                -> "msm_vfe0_video2":0 [ENABLED,IMMUTABLE]

- entity 12: msm_vfe0_video2 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video2
        pad0: Sink
                <- "msm_vfe0_rdi2":1 [ENABLED,IMMUTABLE]

- entity 13: ov5640 1-0078 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev9
        pad0: Source
                [fmt:UYVY2X8/1920x1080 field:none
                 crop:(0,0)/1920x1080]
                -> "msm_csiphy0":0 [ENABLED,IMMUTABLE]
```

## Troubleshooting
### Symptom - Wifi unavailable
* Run lsmod to get a list of the loaded modules, if it doesn't have the modules listed below then there was an issue loading the kernel modules.
```
$ lsmod
Module                  Size  Used by
joydev                 11727  0
bnep                   18397  2
venus                  64810  0
videobuf2_dma_sg       11848  1 venus
v4l2_mem2mem           15875  1 venus
wcn36xx                70557  0
```
* run uname to get the name of the kernel and compare it to the module directory in /lib/modules. There should be a matching directory with the module dependencies installed.
```
$ uname -r
4.4.23-camera-lt-qcom

$ ls /lib/modules/4.4.23-camera-lt-qcom
kernel         modules.alias.bin  modules.builtin.bin  modules.dep.bin  modules.order    modules.symbols
modules.alias  modules.builtin    modules.dep          modules.devname  modules.softdep  modules.symbols.bin
```
* If any of the above steps do not match try to rebuild the camera modules and update them in the rootfs following the instructions [Building and installing the boot and rootfs images.](https://github.com/D3Engineering/410c_camera_support/wiki/D3-Camera-Mezzanine-User-Guide#building-and-deploying-the-boot-and-rootfs-images)

### Symptom - Missing media entity
* Run the media-ctl command below to get a print out of the connected media devices.  In the case that ov5640 is missing the camera may not be connected correctly.

```
$ sudo media-ctl -d /dev/media0 -p

***

- entity 12: msm_vfe0_video2 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video2
        pad0: Sink
                <- "msm_vfe0_rdi2":1 [ENABLED,IMMUTABLE]

## Note that entity 13, ov5640 1-0078 is missing
```

* Check the kernel log for output for the ov5640 driver.  In the following example the camera is either connected to J4, not in the right orientation, or not connected to the mezzanine board.
```
$ dmesg | grep ov5640
[    8.096130] ov5640 1-0078: ov5640_probe: Enter, i2c addr = 0x78
[    8.096421] ov5640 1-0078: Enable HIGH
[    8.096434] ov5640 1-0078: Reset LOW
[    8.099844] ov5640 1-0078: s_power 1
[    8.112279] ov5640 1-0078: Enable LOW
[    8.114303] ov5640 1-0078: Reset High
[    9.285848] ov5640 1-0078: ov5640_read_reg: read reg error -22 on addr 0x78: reg=0x300a
[    9.285852] ov5640 1-0078: could not read ID high
[    9.285856] ov5640 1-0078: s_power 0
```

* Double check the camera connection and orientation, the camera should match the orientation below.
![Camera Connection](images/camera_connection.png)

### Symptom - Image is reversed vertically or horizontally
* The software is configured to have the sensor installed folded over and the board oriented upright with the sensor at the top.
* By default horizontal flip is disabled and vertical flip is enabled.
* If a different orientation is desired it is possible to flip the sensor by modifying the device tree or sending a V4L2 command to the camera subdevice after the video stream has started.
#### Option 1 - modifying the device tree.
* Under the kernel tree find the file 'arch/arm64/boot/dts/qcom/d3-camera-mezzanine.dtsi' and modify the camera_rear@78 component to use different flip settings for the sensor.
     * ovti,vflip; // setting this flag will flip the sensor vertically
     * ovti,hflip; // setting this flag will flip the sensor horizontally
```
camera_rear@78 {
                //  Use a combination of vflip and or hflip to produce the desired sensor orientation.
                ovti,vflip; // setting this flag will flip the sensor vertically
                ovti,hflip; // setting this flag will flip the sensor horizontally
};
```
#### Option 2 - sending v4l2 subdevice control during camera streaming
* Enable the sensor streaming by running gstreamer for the camera.
```
$ /usr/local/share/d3/cam0_gstreamer_example.sh
```
* Find the sensor subdevice using the media-ctl command, the line labeled device node name indicates the subdevice to use for the sensor.  For the 4.4 kernel release 1.0 this is nominally /dev/v4l-subdev9
```
$ sudo media-ctl -p -d /dev/media0
# Note the device node for the ov5640
- entity 13: ov5640 1-0078 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev9
```
* Install and compile yavta or another application to access the subdevice.
** yavta is available from here: [yavta](http://git.ideasonboard.org/?p=yavta.git;a=summary)
* Use yavta or another application to set the horizontal and or vertical flip settings.
```
# display the current device settings
$ ./yavta /dev/v4l-subdev9 --no-query -l
# Note that by default horizontal flip is disabled and vertical flip is enabled.
# control 0x00980914 `Horizontal Flip' min 0 max 1 step 1 default 0 current 0.
# control 0x00980915 `Vertical Flip' min 0 max 1 step 1 default 1 current 1.
# Example of changing horizontal flip, change will take place immediately if camera is streaming
$ ./yavta /dev/v4l-subdev9 --no-query -w '0x00980914 1'
# Example of changing vertical flip, change will take place immediately if camera is streaming
$ ./yavta /dev/v4l-subdev9 --no-query -w '0x00980915 0'
```
# D3 Camera Mezzanine Secondary Sensor
## Adding a second sensor
* To enable the second port goto the device tree file ['arch/arm64/boot/dts/qcom/d3-camera-mezzanine.dtsi'](https://github.com/D3Engineering/linux_kernel_qcomlt/blob/d3/release/ov5640_4.4.23/arch/arm64/boot/dts/qcom/d3-camera-mezzanine.dtsi)
* Enable the commented out sections in both camss and the second ov5640 driver in the blsp. See the example device tree below.
* Each port defined in the device must be attached to a valid sensor in order for the subsystem to complete the bind operation.
    * If both ports are enabled in the device tree but only one sensor is physically connected to the board, then neither sensor will output frames through the camera subsystem driver.
* Note: The second camera on J4 is connected to BLSP6 instead of the CCI.
     * The ovti,use_cci flag must not be set.
     * A different I2C address must be used since both sensors are connected in the device tree to BLSP6.
     * Different flip settings were chosen for the second camera to indicate front and rear facing devices.
     * The connection in conjunction with the CCI hack has some adverse behavior in the 4.4 release 1.0
     * Known problems with the sensor on J4:
          * V4L2 subdevice settings will not function properly.
```
// Example dual camera device tree
&camss {
        ports {
                port@0 {
                        reg = <0>;
                        csiphy0_ep: endpoint {
                                clock-lanes = <1>;
                                data-lanes = <0 2>;
                                qcom,settle-cnt = <0xe>;
                                remote-endpoint = <&ov5640_ep>;
                        };
                };
                port@1 {
                        reg = <1>;
                        csiphy1_ep: endpoint {
                                clock-lanes = <1>;
                                data-lanes = <0 2>;
                                qcom,settle-cnt = <0xe>;
                                remote-endpoint = <&ov564_2_ep>;
                        };
                };
        };
};

&blsp_i2c6 {
        status = "ok";

        camera_rear@78 {
                // This port isn't really connected to I2C-6
                // This is a hack until CCI driver is a full i2c driver.
                // The device connections listed are for port J3 - MIPI CSI0
                compatible = "ovti,ov5640";
                reg = <0x78>;

                ovti,vflip;
                qcom,use_cci;
                enable-gpios = <&msmgpio 34 GPIO_ACTIVE_LOW>;
                reset-gpios = <&msmgpio 35 GPIO_ACTIVE_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&camera_rear_default>;

                clocks = <&gcc GCC_CAMSS_MCLK0_CLK>;
                clock-names = "xclk";
                clock-frequency = <23880000>;

                vdddo-supply = <&camera_vdddo_1v8>;
                vdda-supply = <&camera_vdda_2v8>;
                vddd-supply = <&camera_vddd_1v5>;

                port {
                        ov5640_ep: endpoint {
                                clock-lanes = <1>;
                                data-lanes = <0 2>;
                                remote-endpoint = <&csiphy0_ep>;
                        };
                };
        };

        camera_front@74 {
                // The device connections listed are for port J4 - MIPI CSI1
                compatible = "ovti,ov5640";
                reg = <0x74>;
                ovti,hflip;

                enable-gpios = <&msmgpio 33 GPIO_ACTIVE_LOW>;
                reset-gpios = <&msmgpio 28 GPIO_ACTIVE_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&camera_front_default>;

                clocks = <&gcc GCC_CAMSS_MCLK1_CLK>;
                clock-names = "xclk";
                clock-frequency = <23880000>;

                vdddo-supply = <&camera_vdddo_1v8>;
                vdda-supply = <&camera_vdda_2v8>;
                vddd-supply = <&camera_vddd_1v5>;

                port {
                        ov564_2_ep: endpoint {
                                clock-lanes = <1>;
                                data-lanes = <0 2>;
                                remote-endpoint = <&csiphy1_ep>;
                        };
                };
        };
};
```

