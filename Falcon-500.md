# Overview

<p align="center">
  <img src="https://cdn11.bigcommerce.com/s-7cuph2j78p/images/stencil/1280x1280/products/134/508/217-6515-2__98331.1673993696.jpg?c=1" width="500" height="500" align="center"/>
</p>

<!--- 
Don't mind more HTML + Markdown. Wanted resizing of the image and this just works
--->

> Image Credit: [CTRE Electronics](https://store.ctr-electronics.com/)

The Falcon 500 is an all in one motor controller plus motor. The motor that is used is a brushless DC motor capable of hitting RPMs as high as 6380 and a peak torque of 5.84 Newton metres (Nm). It has a few configurations it can be put in. The first one is being that it comes with a long and short axle that can be swapped out if need be. The second is the addition of an external encoder port that can be seen on the back of the Falcon 500. This is the primary motor and motor controller that is used for our team and it's the only motor that was used during the 2022 - 2023 season.

# Status Lights

> Note: The status lights shown here are the same for the [Victor SPX](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Victor-SPX) and [Talon SRX](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Talon-SRX) as well

Status lights during normal operation 

| LEDs                         | Colors         | Talon SRX State                                                        |
|------------------------------|----------------|----------------------------------------------------------------------- |
| Both                         | Blinking Green | Forward throttle is applied. Blink rate is proportional to Duty Cycle. |
| Both                         | Blinking Red   | Reverse throttle is applied. Blink rate is proportional to Duty Cycle. |
| None                         | None           | No power is being applied to Talon SRX or incorrect polarity           |
| LEDs Alternate               | Off/Orange     | CAN bus detected, robot disabled                                       |
| LEDs Alternate               | Off/Slow Red   | CAN bus/PWM is not detected                                            |
| LEDs Alternate               | Off/Fast Red   | Fault Detected                                                         |
| LEDs Alternate               | Red/Orange     | Damaged Hardware                                                       |
| LEDs Strobe towards (M-)     | Off/Red        | Forward Limit Switch or Forward Soft Limit                             |
| LEDs Strobe towards (M+)     | Off/Red        | Reverse Limit Switch or Reverse Soft Limit                             |
| LED1 Only (closest to M+/V+) | Green/Orange   | In Boot-loader                                                         |
| LEDs Strobe towards (M+)     | Off/Orange     | Thermal Fault / Shutoff (Talon FX Only)                                |

Status lights during calibration

| Status LEDs Blink Code | Talon SRX State        |
| ---------------------- | ---------------------- |
| Flashing Red/Green     | Calibration Mode       |
| Blinking Green         | Successful Calibration |
| Blinking Red           | Failed Calibration     |

B/C CAL button color

| B/C CAL Button Color | Talon SRX State |
| -------------------- | --------------- |
| Solid Red            | Brake Mode      |
| Off                  | Coast Mode      |

> Credit:  
> [WPILib Docs](https://docs.wpilib.org/en/stable/index.html)  
> [WPILib GitHub](https://github.com/wpilibsuite)