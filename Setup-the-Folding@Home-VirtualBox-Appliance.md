
#### Install VirtualBox

##### Windows

- In a web browser, navigate to https://www.virtualbox.org/wiki/Downloads and click on "Windows hosts". This will download a file with a name like `VirtualBox-x.x.x-xxxxxx-Win.exe` to your Downloads directory. This is the installer
- Open the Downloads directory and run the installer
- Click through the installer by hitting Next. You may use default values for all options
- The installer may ask you to reboot your computer. Please do do.

##### Mac OSX

- In a web browser, navigate to https://www.virtualbox.org/wiki/Downloads and click on "OS X hosts". This will download a file with a name like `VirtualBox-x.x.x-xxxxxx-OSX` to your Downloads directory. This is the installer

TBD

##### Linux

You can install VirtualBox using the package manager on your distro or use the instructions here: https://www.virtualbox.org/wiki/Linux_Downloads

#### Download the Folding@Home client appliance

- In a web browser navigate to https://www.dropbox.com/s/geofh861ajw4i5l/Folding_At_Home_Client.ova
- Click on the blue "Download" button and select "Direct download"
  - Note that the file is 1.38 GB so it may take a while to download on a slow connection
- Technical Details about he appliance (feel free to ignore this)
  - VM has LUbuntu 18.04 with minimal changes from base
  - Additional packages installed: fahclient, fahcontrol, fahviewer (https://foldingathome.org/alternative-downloads/)

#### Import the Folding@Home client appliance into VirtualBox

- Find "Oracle VM VirtualBox" in the Programs/Application list in the operating system you are running and start it
- Go to File -> Import Appliance...
- In first screen of "Import Virtual Appliance", select the location where `Folding_At_Home_Client.ova` was downloaded (most likely in your Downloads directory) in the previous step then hit "Next" at the bottom
- You should now see a screen like this
  