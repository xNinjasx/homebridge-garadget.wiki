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
`(optional) You can download with desktop to avoid having to do #3.`
1. Burn the image using Etcher
1. Find the boot and add a extension-less file named `ssh` to the root folder
1. Pop the SD into Pi and turn it on. 
`I am assuming your have it hardwired into your router. `
1. use PuTTY to SSH into your Pi

### Raspi-config instructions
1. sudo raspi-config
1. Select "7 Advance Options -> A1 Expand Filesystem" then Ok
1. Select "2 Change User Password"
1. Select "4 Internationalisation Options"
1. Change Timezone
1. American -> Los_Angeles (Pick your own region)
1. (Optional) "2 Hostname" Change Hostname from "raspberrypi" to "homebridge"
_Helpful if you have multiple raspberrypi and want to identify them._
1. "Finish"
1. Type `sudo shutdown -r now` to reboot

ssh pi@homebridge Use the new password you created. If you changed hostname change that too.

### Source:
https://www.raspberrypi.org/documentation/installation/installing-images/README.md

### Other:
http://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/
Nice way to backup your image and burn. for Mac OSX