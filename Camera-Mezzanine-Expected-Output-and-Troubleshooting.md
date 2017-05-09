# Expected output from successful boot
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
# Nominal camera output after boot from kernel 4.4 release 1.0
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
# Nominal media entity setup after boot from kernel 4.4 release 1.0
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

# Troubleshooting
## Symptom - Wifi unavailable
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