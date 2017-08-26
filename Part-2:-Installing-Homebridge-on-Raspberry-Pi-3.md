# Prerequisites:
*Using puppet to automate most of the homebridge install

# Downloads

# Install
Run the following commands in the terminal
1. `sudo su`
1. `apt-get update`
1. `apt-get install puppet`
1. `puppet module install puppetlabs-apt`
1. `puppet module install puppet-nodejs`
1. `puppet module install dustinrue-homebridgepi`
1. `nano homebridge.pp`
1. type `include homebridgepi` then ^X (ctrl + X)
1. `Y` for yes to save then enter to write the file as homebridge.pp
1. run `puppet apply homebridge.pp`


## Check to see if its running now
1. `systemctl status homebridge`
1. Ctrl + Z to stop

### Source:
https://blog.dustinrue.com/2016/10/install-homebridge-on-raspberrypi-with-puppet/