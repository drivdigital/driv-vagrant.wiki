driv02 is the next setup in the driv-vagrant saga

## Changes

* Private network and port forwarding
The setup has two VM's. The default is using private network which means the host does not need to access sites via port 8080.  
**Note:** For WordPress and Magento you may have to update your `dev.sql` to fix `home_url` etc.   
If you need to run with port forwarding (site.dev:8080). Run `vagrant up vm2`

* PHP7 is the default PHP  
The box now running PHP 7 as default. If your requirements is PHP 5.6, you can change the version in `<project>/config/php-config.ini`


## New

* NFS
For faster file syncing of the shared folder

* Installed Mailcatcher  
For catching and reading mail. Navigate to `mail.dev[:8080]`

## Known issues

* Some VPN clients may cause conflicts with the setup if the VPN client is active. Disconnect the client before running Vagrant