driv02 is the next setup in the driv-vagrant saga

## Changes

* Private network and port forwarding  
The setup now supports both private network (vm1,default) and port forwarding (vm2)   
The default (vm1) is using private network which means the host machine does not need to access sites via port 8080.  
If you need to run with the previous scheme with port forwarding (site.dev:8080) use  
`vagrant up vm2`, `vagrant ssh vm2` etc.  
Eg. Wordpress: `UPDATE wp_options SET option_value = 'http://website_name.dev' WHERE option_name in ('home', 'siteurl');`  
**Note: For WordPress and Magento projects you may have to update your `dev.sql` in order to fix `home_url` etc.**   
* PHP7 is the default PHP  
The box is now running PHP 7 as default. The version can be changed per project in `<project>/config/php-config.ini`


## New

* NFS  
Makes syncing shared folder faster
* Mailcatcher  
For catching and reading mail.  
Navigate to `mail.dev[:8080]` in order to view mail messages.
* Logs  
UI for reading server logs.  
Navigate to `logs.dev[:8080]` in order to read logs.

## Known issues

* https://github.com/drivdigital/driv-vagrant/issues/18
* Some VPN clients may cause conflicts if the VPN client is active. Disconnect the client before running Vagrant