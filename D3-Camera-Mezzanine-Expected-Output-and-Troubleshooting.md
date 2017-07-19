# Expected output from successful boot
The application media-ctl can be used to determine if the ov5640 was successfully configured.
* Run lsmod to get a list of the loaded modules.
```
$ lsmod
Module                  Size  Used by
venus_enc              24576  0
venus_dec              20480  0
qcom_wcnss_pil         16384  0
ov5640                 32768  1
venus_core             61440  2 venus_dec,venus_enc
qcom_camss             73728  0
videobuf2_dma_sg       24576  3 venus_dec,qcom_camss,venus_enc
mdt_loader             16384  2 qcom_wcnss_pil,venus_core
videobuf2_memops       16384  1 videobuf2_dma_sg
v4l2_mem2mem           24576  3 venus_dec,venus_enc,venus_core
videobuf2_v4l2         24576  4 venus_dec,qcom_camss,venus_enc,v4l2_mem2mem
qcom_cci               53248  1 ov5640
videobuf2_core         45056  6 venus_dec,qcom_camss,venus_enc,venus_core,v4l2_mem2mem,videobuf2_v4l2
msm_rng                16384  0
rng_core               20480  1 msm_rng
ip_tables              24576  0
x_tables               36864  1 ip_tables
```

* Examine the kernel log for ov5640 driver setup
```
# Nominal camera output after boot from kernel 4.4 release 1.0
$ dmesg | grep ov5640
[    9.989777] ov5640 1-0078: ov5640_probe: Enter, i2c addr = 0x78
[    9.990406] ov5640 1-0078: Enable HIGH
[    9.994825] ov5640 1-0078: Reset LOW
[   10.010628] ov5640 1-0078: s_power 1
[   10.030308] ov5640 1-0078: Enable LOW
[   10.032359] ov5640 1-0078: Reset High
[   10.248660] ov5640 1-0078: OV5640 detected at address 0x78
[   10.250110] ov5640 1-0078: s_power 0
[   10.250188] ov5640 1-0078: ov5640_entity_init_cfg: Enter
[   10.268694] ov5640 1-0078: ov5640_open: Enter
[   10.268698] ov5640 1-0078: ov5640_entity_init_cfg: Enter
```

* Run the media-ctl command below to get a print out of the connected media devices.  Look for the entity: ov5640 1-0078, and that it should be connected to csiphy0 when the camera is installed in J3.
```
# Nominal media entity setup after NV12 setup for cam0 on kernel 4.9 release 1.1
$ sudo media-ctl -d /dev/media1 -p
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
            type Node subtype V4L flags 0
            device node name /dev/v4l-subdev0
        pad0: Sink
                <- "ov5640 1-0078":0 [ENABLED,IMMUTABLE]
        pad1: Source
                -> "msm_csid0":0 [ENABLED]
                -> "msm_csid1":0 []

- entity 4: msm_csiphy1 (2 pads, 2 links)
            type Node subtype V4L flags 0
            device node name /dev/v4l-subdev1
        pad0: Sink
        pad1: Source
                -> "msm_csid0":0 []
                -> "msm_csid1":0 []

- entity 7: msm_csid0 (2 pads, 4 links)
            type Node subtype V4L flags 0
            device node name /dev/v4l-subdev2
        pad0: Sink
                <- "msm_csiphy0":1 [ENABLED]
                <- "msm_csiphy1":1 []
        pad1: Source
                -> "msm_ispif0":0 [ENABLED]
                -> "msm_ispif1":0 []

- entity 10: msm_csid1 (2 pads, 4 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev3
        pad0: Sink
                <- "msm_csiphy0":1 []
                <- "msm_csiphy1":1 []
        pad1: Source
                -> "msm_ispif0":0 []
                -> "msm_ispif1":0 []

- entity 13: msm_ispif0 (2 pads, 6 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev4
        pad0: Sink
                <- "msm_csid0":1 [ENABLED]
                <- "msm_csid1":1 []
        pad1: Source
                -> "msm_vfe0_rdi0":0 []
                -> "msm_vfe0_rdi1":0 []
                -> "msm_vfe0_rdi2":0 []
                -> "msm_vfe0_pix":0 [ENABLED]

- entity 16: msm_ispif1 (2 pads, 6 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev5
        pad0: Sink
                <- "msm_csid0":1 []
                <- "msm_csid1":1 []
        pad1: Source
                -> "msm_vfe0_rdi0":0 []
                -> "msm_vfe0_rdi1":0 []
                -> "msm_vfe0_rdi2":0 []
                -> "msm_vfe0_pix":0 []

- entity 19: msm_vfe0_rdi0 (2 pads, 3 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev6
        pad0: Sink
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                -> "msm_vfe0_video0":0 [ENABLED,IMMUTABLE]

- entity 22: msm_vfe0_video0 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video0
        pad0: Sink
                <- "msm_vfe0_rdi0":1 [ENABLED,IMMUTABLE]

- entity 28: msm_vfe0_rdi1 (2 pads, 3 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev7
        pad0: Sink
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                -> "msm_vfe0_video1":0 [ENABLED,IMMUTABLE]

- entity 31: msm_vfe0_video1 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video1
        pad0: Sink
                <- "msm_vfe0_rdi1":1 [ENABLED,IMMUTABLE]

- entity 37: msm_vfe0_rdi2 (2 pads, 3 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev8
        pad0: Sink
                <- "msm_ispif0":1 []
                <- "msm_ispif1":1 []
        pad1: Source
                -> "msm_vfe0_video2":0 [ENABLED,IMMUTABLE]

- entity 40: msm_vfe0_video2 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video2
        pad0: Sink
                <- "msm_vfe0_rdi2":1 [ENABLED,IMMUTABLE]

- entity 46: msm_vfe0_pix (2 pads, 3 links)
             type Node subtype V4L flags 0
             device node name /dev/v4l-subdev9
        pad0: Sink
                <- "msm_ispif0":1 [ENABLED]
                <- "msm_ispif1":1 []
        pad1: Source
                -> "msm_vfe0_video3":0 [ENABLED,IMMUTABLE]

- entity 49: msm_vfe0_video3 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video3
        pad0: Sink
                <- "msm_vfe0_pix":1 [ENABLED,IMMUTABLE]

- entity 87: ov5640 1-0078 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev10
        pad0: Source
                [fmt:UYVY8_2X8/1920x1080 field:none
                 crop:(0,0)/1920x1080]
                -> "msm_csiphy0":0 [ENABLED,IMMUTABLE]

```

# Troubleshooting
## Symptom - Wifi unavailable
* Run lsmod to get a list of the loaded modules, if it doesn't have the modules listed below then there was an issue loading the kernel modules.
```
$ lsmod
Module                  Size  Used by
venus_enc              24576  0
venus_dec              20480  0
qcom_wcnss_pil         16384  0
ov5640                 32768  1
venus_core             61440  2 venus_dec,venus_enc
qcom_camss             73728  0
videobuf2_dma_sg       24576  3 venus_dec,qcom_camss,venus_enc
mdt_loader             16384  2 qcom_wcnss_pil,venus_core
videobuf2_memops       16384  1 videobuf2_dma_sg
v4l2_mem2mem           24576  3 venus_dec,venus_enc,venus_core
videobuf2_v4l2         24576  4 venus_dec,qcom_camss,venus_enc,v4l2_mem2mem
qcom_cci               53248  1 ov5640
videobuf2_core         45056  6 venus_dec,qcom_camss,venus_enc,venus_core,v4l2_mem2mem,videobuf2_v4l2
msm_rng                16384  0
rng_core               20480  1 msm_rng
ip_tables              24576  0
x_tables               36864  1 ip_tables

```
* run uname to get the name of the kernel and compare it to the module directory in /lib/modules. There should be a matching directory with the module dependencies installed.
```
$ uname -r
4.9-camera-lt-qcom

$ ls /lib/modules/4.9-camera-lt-qcom
kernel         modules.alias.bin  modules.builtin.bin  modules.dep.bin  modules.order    modules.symbols
modules.alias  modules.builtin    modules.dep          modules.devname  modules.softdep  modules.symbols.bin
```
* If any of the above steps do not match try to rebuild the camera modules and update them in the rootfs following the instructions [Building and installing the boot and rootfs images.](https://github.com/D3Engineering/410c_camera_support/wiki/D3-Camera-Mezzanine-User-Guide#building-and-deploying-the-boot-and-rootfs-images)

* Check that the modem firmware files are available on the target. If the files listed below are missing from the lib/firmware folder then they should be installed to the rootfs.  
* Note: Release 1.1 was missing the firmware files.  Please use Release 1.1.1.

```
$ ls /lib/firmware/wcnss.*
wcnss.b00  wcnss.b01  wcnss.b02  wcnss.b04  wcnss.b06  wcnss.b09  wcnss.b10  wcnss.b11  wcnss.mdt
```


* If the modules are available and match the kernel uname and firmware files are on the target then look for any errors in the kernel log.
```
$ dmesg | grep wcnss
```

## Symptom - Missing media entity
* Run the media-ctl command below to get a print out of the connected media devices.  In the case that ov5640 is missing the camera may not be connected correctly.

```
$ sudo media-ctl -d /dev/media1 -p

***

- entity 49: msm_vfe0_video3 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video3
        pad0: Sink
                <- "msm_vfe0_pix":1 [ENABLED,IMMUTABLE]

# Note that entity 87, ov5640 1-0078 is missing
```

* Note that from version 4.4 to version 4.9 the media device has switched from /dev/media0 to /dev/media1.
     * Find and use the media device related to qcom-camss.

```
$ sudo media-ctl -d /dev/media0 -p 
Media controller API version 0.1.0

Media device information
------------------------
driver          msm_cci 
***

# CCI is the incorrect media device
$ sudo media-ctl -d /dev/media1 -p 
------------------------
driver          qcom-camss
model           Qualcomm Camera Subsystem
***
# qcom-camss is the correct media device.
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

## Symptom - Image is reversed vertically or horizontally
* The software is configured to have the sensor installed folded over and the board oriented upright with the sensor at the top.  
* By default horizontal flip is disabled and vertical flip is enabled.
* If a different orientation is desired it is possible to flip the sensor by modifying the device tree or sending a V4L2 command to the camera subdevice after the video stream has started.
### Option 1 - modifying the device tree.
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
### Option 2 - sending v4l2 subdevice control during camera streaming
* Enable the sensor streaming by running gstreamer for the camera.
```
$ /usr/local/share/d3/cam0_gstreamer_example.sh
```
* Find the sensor subdevice using the media-ctl command, the line labeled device node name indicates the subdevice to use for the sensor.  For the 4.9 kernel release 1.1 this is nominally /dev/v4l-subdev10
```
$ sudo media-ctl -p -d /dev/media1
# Note the device node for the ov5640
- entity 87: ov5640 1-0078 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev10
        pad0: Source
                [fmt:UYVY8_2X8/1920x1080 field:none
                 crop:(0,0)/1920x1080]
                -> "msm_csiphy0":0 [ENABLED,IMMUTABLE]
```
* Install and compile yavta or another application to access the subdevice.
** yavta is available from here: [yavta](http://git.ideasonboard.org/?p=yavta.git;a=summary)
* Use yavta or another application to set the horizontal and or vertical flip settings.
```
# display the current device settings
$ ./yavta /dev/v4l-subdev10 --no-query -l
# Note that by default horizontal flip is disabled and vertical flip is enabled.
# control 0x00980914 `Horizontal Flip' min 0 max 1 step 1 default 0 current 0.
# control 0x00980915 `Vertical Flip' min 0 max 1 step 1 default 1 current 1.
# Example of changing horizontal flip, change will take place immediately if camera is streaming
$ ./yavta /dev/v4l-subdev10 --no-query -w '0x00980914 1'
# Example of changing vertical flip, change will take place immediately if camera is streaming
$ ./yavta /dev/v4l-subdev10 --no-query -w '0x00980915 0'
```