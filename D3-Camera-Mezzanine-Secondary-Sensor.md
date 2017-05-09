# Adding a second sensor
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