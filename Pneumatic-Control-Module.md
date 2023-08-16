# Overview

<p align="center">
  <img src="https://cdn11.bigcommerce.com/s-7cuph2j78p/images/stencil/1280x1280/products/159/588/PCM__51443.1641570559.jpg?c=1" width="500" height="500" align="center"/>
</p>

<!--- 
Don't mind more HTML + Markdown. Wanted resizing of the image and this just works
--->

> Image Credit: [CTRE Electronics](https://store.ctr-electronics.com/)

The Pneumatic Control Module, or PCM for short, controls the compressor and solenoids that are used for the robot. This is also where the pneumatic pressure sensor gets attached to. It is powered from the 20 amp fuse on the [PDP](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Power-Distribution-Panel).

<!--- 
TODO: Add info about the limits set by First on the compressor.
TODO: Add general info about pneumatics on another wiki page
--->

# Status Lights:

Standard LED Status:

| LED    | Strobe                  | Slow                                                  | Long             |
| ------ | ----------------------- | ----------------------------------------------------- | ---------------- |
| Green  | No Fault, Robot Enabled | Sticky Fault                                          | NA               |
| Orange | NA                      | Sticky Fault                                          | NA               |
| Red    | NA                      | No CAN Comm or Solenoid Fault (Blinks Solenoid Index) | Compressor Fault |

If the LEDs are not in the Standard LED Status table. See the table below:

| LED          | Problems                    |
| ------------ | --------------------------- |
| Red/Orange   | Damaged Hardware            |
| Green/Orange | In Bootloader               |
| No LED       | No Power/Incorrect Polarity |

> When updating the firmware of the PCM, it is normal to have the LEDs alternate between green/orange. It should return to normal when the firmware update is complete

> Credit:  
> [WPILib Docs](https://docs.wpilib.org/en/stable/index.html)  
> [WPILib GitHub](https://github.com/wpilibsuite)