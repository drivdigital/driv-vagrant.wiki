driv02 is the next setup in the driv-vagrant saga

## Changes

* Private network is the default vm.  
When you run `vagrant up` from the host the VM will boot up as a `private network` meaning it is not necessary to access sites via port 8080 from the host machine. If you want to run the box with port forwarding use `vagrant up vm2`, `vagrant ssh vm2` etc.

* PHP7 is the default PHP  
The box now runs PHP 7 as default. If you need to run PHP 5.6 run `vagrant ssh` `phpswitch 7` `sudo service apache2 restart`



