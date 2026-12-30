# IDM-Setup-and-Lifetime-Activation
Complete Internet Download Manager setup, configuration and lifetime activation guide for Windows.
# IDM Setup and life Time Activation Script

# Features
* Complete IDM installation and setup instructions.
* Browser integration and configuration guidance.
* Download management and scheduling information.
* IDM trial period information.
* IDM freeze trial and activation with registry key lock method
* Activation and trial persist even after installing IDM updates
* IDM trial reset
* Fully open source
* Based on the transparent batch script

# Download / How to Get Started

First fresh download [Internet Download Manager](https://idmlover.net/download/). Make sure previous IDM files are removed/uninstalled if there are any.
**Follow these steps:**
* Open the provided IDM website.
* Navigate to the download section.
* Download the latest available IDM installer.
* Save the installation file to your computer.
* Open the downloaded installer.
* Follow the installation instructions.
* Launch Internet Download Manager after installation.

# How to Configure IDM

After installation, configure the application according to your preferences.

* Open Internet Download Manager.
* Navigate to Options.
* Configure browser integration.
* Review download categories.
* Configure download notifications.
* Set your preferred download directory.
* Adjust connection settings according to your internet connection.

# How to Register IDM
For continued use, follow the license registration procedure:
* Download the file IAS.cmd.
* Open File Explorer, go to the Downloads folder, and find IAS.cmd.
* Double-click on IAS.cmd, then click Run, and select Yes when prompted.
* Press 3 and wait a few seconds. Then press 2, wait again, and it will complete automatically.
* Finally, press 0 to exit.
* You’ll now see the activation options just follow the on-screen instructions.
* That’s all.

# Information
## Freeze Trial
* IDM provides a 30-day trial period, you can use this option in the script to lock this trial period for the lifetime so that you won’t have to reset the trial again and your trial won’t expire.
* This method requires the Internet at the time of applying this option.
* IDM updates can be installed directly without having to freeze it again.

## Activation
(**Currently not working**)

* This script applies the registry lock method to activate the Internet download manager (IDM).
* This method requires the Internet at the time of activation.
* IDM updates can be installed directly without having to activate it again.
* After the activation, if in some cases, IDM starts to show an activation nag screen, then just run the activation option again without using the reset option.

## Reset IDM Activation / Trial
* Internet download manager provides a 30-day trial period, you can use this script to reset this Activation / Trial period whenever you want.
* This option also can be used to restore status if in case IDM reports a fake serial key and other similar errors.

## OS requirement
* The project is supported for Windows 7/8/8.1/10/11 and their Server equivalent.
* The PowerShell method to run IAS is supported on Windows 8 and higher.

## Advanced Info
* To activate in unattended mode, run the script with the /act parameter.
* To freeze the trial in unattended mode, run the script with the /frz parameter.
* To reset in unattended mode, run the script with the /res parameter.

# Troubleshooting
## IDM Is Not Installing
Check the installer, available storage and Windows permissions. Download a fresh installer from the official website if necessary.
## IDM Is Not Detecting Browser Downloads
Open IDM Options, check the General tab and verify browser integration settings.
## IDM Registration Error
Verify your purchased license information and internet connection. Contact official IDM support if the problem persists.
## IDM Is Not Resuming Downloads
Some download servers do not support resuming interrupted downloads. Check the server's capabilities.
## IDM Is Not Updating
Verify your internet connection and ensure that your Windows system meets the application's compatibility requirements.
# How Does IDM Work?
Internet Download Manager is designed to manage internet downloads through a dedicated application interface. It organizes downloadable files, supports dynamic file segmentation, manages download queues and integrates with compatible web browsers. Its download management features help users organize multiple downloads and monitor their progress from one place.

# Screenshots
![IAS](https://github.com/lstprjct/IDM-Activation-Script/assets/88411318/fafdb481-c497-464f-b1e6-9a4254eaf880)

![IAS_Freeze_Trial](https://github.com/lstprjct/IDM-Activation-Script/assets/88411318/76b36582-8cf4-4d1e-870f-6e8e57c80a87)

# Additional Resources
* **Project Website:** https://idmlover.net/
* **License Information:** LICENSE-NOTICE.md
* **Project Updates:** CHANGELOG.md
* **Documentation:** Open Source
