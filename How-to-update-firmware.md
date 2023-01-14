To update PIP:
       Find the path to python.exe:
                Go to the windows search bar and search “python”
                The folder where python is downloaded
      (the path to python.exe)/python.exe -m pip install -- upgrade pip

To update WPILib on the laptop:
      [Instructions we used](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) 
      Go to https://github.com/wpilibsuite/allwpilib/releases/tag/v2023.1.1
      Download the asset that corresponds to your OS

     If you have windows 10:
              Close the github download page
              Right click and click mount
              Click on .exe
              Start on the installer
              Tools only: installs just the WPILip tools (Pathweaver, Shuffleboard, robotBuilder, SysID, Glass, and OutlineViewer) and JDK
              Everything: installs the full development environment (VS code, extensions, all dependencies), WPILib tools, and JDK
              finish the installer


Update requirements to current year:
      To update requirements.txt to new year: 
              Change the year in the txt file and then “pip install -r requirements.txt”