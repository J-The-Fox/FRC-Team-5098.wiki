# Overview

<p align="center">
  <img src="https://cdn11.bigcommerce.com/s-7cuph2j78p/images/stencil/1280x1280/products/178/587/VRM__22344.1641570374.jpg?c=1" width="500" height="500" align="center"/>
</p>

<!--- 
Don't mind more HTML + Markdown. Wanted resizing of the image and this just works
--->

> Image Credit: [CTRE Electronics](https://store.ctr-electronics.com/)

The Voltage Regulator Module, or VRM for short, takes power from the [PDP](https://github.com/J-The-Fox/FRC-Team-5098/wiki/Power-Distribution-Panel) and converts it to 5v and 12v outputs. Both the 5v and 12v side have 500 milliamps and 2 amp ports that can be used for powering devices. The main ones that will be used is a 12v 2 amp port for the open mesh radio and one 5v 2 amp port for any [CANCoders](https://github.com/J-The-Fox/FRC-Team-5098/wiki/CANCoder) that might be attached to the robot. These can also be used for things like LEDs or another micro controller such as an Arduino if you want those on the robot. All of these were used on the 2022 - 2023 season robot. 

# Status Lights

The status LEDs on the VRM indicate the state of the two power supplies. If the supply is functioning properly the LED should be lit bright green. If the LED is not lit or is dim, the output may be shorted or drawing too much current.

> Credit:  
> [WPILib Docs](https://docs.wpilib.org/en/stable/index.html)  
> [WPILib GitHub](https://github.com/wpilibsuite)