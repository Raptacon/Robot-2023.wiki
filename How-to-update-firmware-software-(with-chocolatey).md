To update PIP (Software)
* Find the path to python.exe
     * Go to the windows search bar and search “python”
     * The folder where python is downloaded
* Put ‘(the path to python.exe)/python.exe -m pip install -- upgrade pip’ in vs code
To update WPILib on the laptop (Software)
* [Instructions we used](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) 
* Go to https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html
* Scroll down to “downloading”
* download
* Download the asset that corresponds to your OS
* If you have windows 10
     * Close the github download page
     * Right click and click mount
     * Click on .exe
     * Start on the installer
     * Tools only: installs just the WPILip tools (Pathweaver, Shuffleboard, robotBuilder, SysID, Glass, and OutlineViewer) and JDK
     * Everything: installs the full development environment (VS code, extensions, all dependencies), WPILib tools, and JDK
     * finish the installer
If commands2 isn't installed
* Run "python -m pip install -U robotpy[commands2]"


Update requirements to current year (Software)
* To update requirements.txt to new year 
     * Change the year in the txt file and then “pip install -r requirements.txt”


To update the robot's firmware and images to a different year (Firmware)
* Download gametools (if not already installed)
* Go to [this link](https://www.ni.com/en-us/support/downloads/drivers/download.frc-game-tools.html#473762) and download 
* Go to the file and 
     * Right click and click open
     * Click on .exe
     * Go though the installer
          * When it asks to allow the removal of a past years FRC gametools, accept
          * This takes awhile
     * After it downloads it will restart the computer

To reimage the robot (Firmware)
* Open the FRC roboRIO imaging tool
* Connect to the robot either wirelessly or wired(2023 us think wired is easier)
* If the “update firmware” option is grayed out, it’s up to date
* Click format target

If it’s a new RoboRio 2: install stuff onto the micro SD card (Firmware)
* The link we used: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/roborio2-imaging.html
* Get the micro SD card
* Get a way to connect the SD card to the computer
* Download BalenaEtcher
     * Go to https://www.balena.io/etcher
     * Click “download Etcher”
     * Go through the installer
     * Launch
     * Locate the image file you want to copy to the microSD card
     * Select the destination microSD device
     * Press flash

After reimaging you need to redownload python onto the robot (Firmware)
* You need new virtual environment
     * Look below for steps
* You need to be connected to internet
* Go to robot.py documentation
* https://robotpy.readthedocs.io/projects/pyfrc/en/stable/ (robot.py)
* Go to installation -> robot installation
* Once installed type “python -m robotpy_installer download-python”
* Install python
* Run “python -m robotpy_installer”
* Run “Python -m robotpy_installer download -r .\deploy_utils\Installer-script-win\pip_requirements.txt”
* Connect to the robot
* install python through “python -m robotpy_installer install-python”
* Run “Python -m robotpy_installer install -r .\deploy_utils\Installer-script-win\pip_requirements.txt”
* Run “python -m robotpy_installer install robotpy[commands2]“
* Make sure the motor controllers are updated, which is different for each robot
Test if all of the firmware is updated
* Go to vs code and deploy main code to the robot
     * Connect to robot
     * Got to vscode terminal and type in (py robot.py deploy) then press enter
* Open up drive station and if deployed successfully it should work 

How to download new virtual environment (Firmware)
* Go to VS code
* Input “python -m venv ” + whatever you want to call it
* Create new terminal

How to upgrade motor firmware (Firmware)
* Open or download the current version of phoenix tuner(2023: phoenix tuner X)
     * Go to the three lines in the top right corner
     * Go to settings
     * Run temporary diagnostic server
* Connect to the robot and go to settings and choose how you are connecting
* Go back to devices and click on the square in the upper right corner of each device you want to update
* Click on the up arrow on the upper toolbar to update.
* Wait
* Restart the robot