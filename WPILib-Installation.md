# WPILib Installation

**To install WPILib, follow the steps below**  

> Note: If you are using MacOS. You will need the Command Line Developer Tools installed. WPILib is working on removing this requirement but in the meantime you can install it by opening the terminal and running the command `xcode-select --install`

1. Download the WPILib Installer from the [allwpilib](https://github.com/wpilibsuite/allwpilib/releases) GitHub Repo. Make sure to download the correct installer for your platform.
   - As a safety measure, you can verify the checksum of the file before installation to make sure nothing was tampered with. This will use the sha256 checksum instead of the md5. Although both will work
     - On Linux: Open a terminal and run the command `sha256sum <path_to_installer>`. Then verify that the checksum matches
     - On MacOS: Open the terminal and run the command `openssl sha256 <path_to_installer>` Then verify that the checksum matches
     - On Windows: Open `command prompt` or `powershell` and run the command `certutil -hashfile <path_to_installer> SHA256` Then verify that the checksum matches  
2. Extract the WPILib archive (if on Linux) and run the installer (If you want to install for all users, run the installer with elevated permissions)
3. Download VSCode through the installer and hit next.
4. Wait for it to install. Once it completes, you can start using WPILib. VSCode will be located at `~/wpilib/year/vscode/VSCode`. You can make a shortcut if you don't want to keep going to the folder.
5. Installation Complete

**Post Installation**  
If you would like to install any extra extensions on your VSCode install, you can do it now.