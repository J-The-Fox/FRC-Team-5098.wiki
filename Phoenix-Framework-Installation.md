# Phoenix Framework Installation

How to install the Phoenix Framework for CTRE devices

## For Windows

> Note: Requires a 64-bit system

**Main Installer**
1. Download the executable and run the installer
2. Follow the steps in the installer
3. This will give you Phoenix Tuner v1 as well as the required drivers and software for the Phoenix Framework

**Phoenix Tuner X (Optional)**
1. Available through the app store.

## For Linux and MacOS

> Note: This will *not* install Phoenix Tuner v1 nor any of the framework. This will allow you to use the framework through WPILib and VSCode

1. Download the zip file for your platform
2. Extract the zip file and follow the instructions in the README (see below)

README.txt
```txt
The purpose of this document is to give instruction to manually install
CTRE Phoenix FRC Libraries.

BEFORE CONTINUING, INSTALL WPILIB AS DOCUMENTED HERE:
https://docs.wpilib.org/en/stable/

It is also highly recommended that you read the Phoenix documentation and follow those steps in order:
https://phoenix-documentation.readthedocs.io/en/stable/index.html



To Install Phoenix on your Workstation:

There are three folders contained in this archive-
- "maven"
- "vendordeps"
- "Robotbuilder"

For VSCode Integration:
Place the "maven" and "vendordeps" folders inside the WPILib installation folder.
This is typically located in ~/wpilib/2023.

Instructions on adding Phoenix to your FRC vscode project can be found here:
https://phoenix-documentation.readthedocs.io/en/latest/ch05a_CppJava.html


For Robotbuilder:
The Robotbuilder folder contains Robotbuilder extensions for using CTRE classes.
It currently contains the Talon FX, CANCoder, Talon SRX, Victor SPX, CANifier, and Pigeon IMU extensions.

Take the desired extension folder (eg. "Talon SRX") and place it in
~\wpilib\2023\Robotbuilder\extensions.
```

Credit to CTRE