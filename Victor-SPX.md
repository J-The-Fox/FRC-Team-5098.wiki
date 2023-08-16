# Overview 

<p align="center">
  <img src="https://cdn11.bigcommerce.com/s-7cuph2j78p/images/stencil/1280x1280/products/177/530/vsx_pic1__88956.1623362278.jpg?c=1" width="500" height="500" align="center"/>
</p>

<!--- 
Don't mind more HTML + Markdown. Wanted resizing of the image and this just works
--->

> Image Credit: [CTRE Electronics](https://store.ctr-electronics.com/)

The Victor SPX is a motor controller used for controlling motors. We only have a small handful of these and since they don't support the use of external encoders, they aren't used too much for our bots. We mainly stick to using the [Talon SRX](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Talon-SRX) for our motor control

# Status Lights

> Note: The status lights shown here are the same for the [Talon SRX](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Talon-SRX) and [Falcon 500](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Falcon-500) as well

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