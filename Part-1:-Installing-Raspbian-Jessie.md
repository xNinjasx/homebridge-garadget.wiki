# Intro:

This guide will help you install an OS on your SD card for use in a Raspberry Pi 3 using a Mac OS.
You can find instructions for [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md) and [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md).

# Download:
https://www.raspberrypi.org/downloads/raspbian/
https://etcher.io/
http://www.putty.org/

# Install:
### Operating System install
1. Download Rasbian Image (Probably lite)

_1a.(optional) You can download with desktop to avoid having to do #3._
2. Burn the image using Etcher
3. Find the boot and add a extension-less file named `ssh` to the root folder
4. Pop the SD into Pi and turn it on. 
4a. I am assuming your have it hardwired into your router. 
5. use PuTTY to SSH into your Pi
6. sudo raspi-config
### Raspi-config instructions
1. Select "1 Expand Filesystem" then Ok
1. Select "2 Change User Password"
1. Select "4 Internationalisation Options"
1. Change Timezone
1. American -> Los_Angeles (Pick your own region)
1. (Optional) "8 Advanced Options" -> "A2 Hostname" Change Hostname from "raspberrypi" to "homebridge"
Helpful if you have multiple raspberrypi and want to identify them.
1. "Finish"
1. Restart - "Yes"

ssh pi@homebridge Use the new password you created. If you changed hostname change that too.

### Source:
https://www.raspberrypi.org/documentation/installation/installing-images/README.md

### Other:
http://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/
Nice way to backup your image and burn. for Mac OSX