# Overview

<p align="center">
  <img src="https://cdn11.bigcommerce.com/s-7cuph2j78p/images/stencil/1280x1280/products/188/586/PDP__05475.1641569906.jpg?c=1" width="500" height="500" align="center"/>
</p>

<!--- 
Don't mind more HTML + Markdown. Wanted resizing of the image and this just works
--->

The Power Distribution Panel or PDP for short is where all incoming power from the battery gets separated out and regulated for all other connected devices. The PDP consists of 8 40 Amp fuse slots and 8 30 Amp fuse slots. The 40 amp ports are mainly used for things like motor controllers. The smaller 30 amp ports can also be used for motors but are also used for things like the limelight, as well as other devices that might need more than 20 amps. There are 2 additional fuses near the opposite side of the battery connector, These hold 10 and 20 amp fuses and can power things like the Pneumatic Control Module, the RoboRio and the Voltage Regulator Module. The PDP communicates via the CAN Bus and must be hooked up to it for normal operation

# Status Lights

Standard LED Status:

| LEDs   | Strobe                   | Slow                      |
| ------ | ------------------------ | ------------------------- |
| Green  | No Fault - Robot Enabled | No Fault - Robot Disabled |
| Orange | NA                       | Sticky Fault              |
| Red    | NA                       | No CAN Comm               |

If the LEDs are not in the Standard LED Status table. See the table below:

| LED Colors   | Problem                       |
| ------------ | ----------------------------- |
| Red/Orange   | Damaged Hardware              |
| Green/Orange | In Bootloader                 |
| No LED       | No Power / Incorrect Polarity |

> When updating the firmware of the PDP, it is normal to have the LEDs alternate between green/orange. It should return to normal when the firmware update is complete

> Credit:  
> [WPILib Docs](https://docs.wpilib.org/en/stable/index.html)  
> [WPILib GitHub](https://github.com/wpilibsuite)