## Install Garadget Plugin

1. `sudo npm install -g homebridge-garadget`
1. `cd ~/.homebridge`
1. `nano config.json`
1. Take a look at the [sample-config.json](https://github.com/xNinjasx/homebridge-garadget/blob/master/sample-config.json).
1. Add "Config.json" example below to your config.json under "description": above "platforms": if you have one.
1. Replace <<Device ID>> and <<Access Token>>
1. Optional if you want to add two of these and make one a bypass you can change the "bypass" to `1`
1. Ctrl + X then `Y` to save
1. restart `Shutdown -r now`
Puppet will "Configures Homebridge to run as root and start at system boot using systemd."
Add this to your config.json under "description": above "platforms": if you have one.

### Config.json
``` "accessories": [{```
     ```"accessory": "Garadget",```
     ```"name": "Garage Door",```
     ```"cloudURL": "https://api.particle.io/v1/devices/",```
     ```"deviceID": "<<Device ID>>",```
     ```"access_token": "<<Access Token>>",```
     ```"bypass": "0",```
     ```"args": "{STATE}"```

   ```}]```

* You may change the "name": but not "accessory":
* Check out https://github.com/markwj/homebridge-pi to add temp