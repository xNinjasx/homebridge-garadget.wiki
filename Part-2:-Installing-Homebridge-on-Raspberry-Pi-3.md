# Prerequisites:

# Downloads

# Install

sudo raspi-config

1. Select "1 Expand Filesystem" then Ok
1. Select "2 Change User Password"
1. Select "4 Internationalisation Options"
1. Change Timezone
1. American -> Los_Angeles (Pick your own region)
1. (Optional) "8 Advanced Options" -> "A2 Hostname" Change Hostname from "raspberrypi" to "homebridge"
Helpful if you have multiple raspberrypi and want to identify them.
1. "Finish"
1. Restart - "Yes"

ssh pi@raspberrypi Use the new password you created. If you changed hostname change that too.



systemctl status homebridge

### Source:
https://blog.dustinrue.com/2016/10/install-homebridge-on-raspberrypi-with-puppet/