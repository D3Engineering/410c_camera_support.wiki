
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
*Download the 96boards 16.09 release components from here [Debian 16.09 Release](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/)
**Download the bootloader for 16.09 here [16.09 boot image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/boot-linaro-jessie-qcom-snapdragon-arm64-20161006-144.img.gz)
**Download the rootfs for 16.09 here 
[16.09 root file system image](https://builds.96boards.org/releases/dragonboard410c/linaro/debian/16.09/linaro-jessie-alip-qcom-snapdragon-arm64-20161006-144.img.gz)
 
Download the bootloader for the camera board D3 github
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
