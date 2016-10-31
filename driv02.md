driv02 is the next setup in the driv-vagrant saga

## Changes

* Private network is the default vm.  
When you run `vagrant up` from the host, the VM will boot up as a `private network`. This means that sites are accessed _without_ the port number 8080 from the host machine. If you want to run the box with port forwarding use `vagrant up vm2`, `vagrant ssh vm2` etc.

* PHP7 is the default PHP  
The box now running PHP 7 as default. If your requirements is PHP 5.6, you can change the version in `<project>/config/php-config.ini`

* NFS
For faster file syncing of the shared folder

* Installed Mailcatcher
For catching and reading mail. Navigate to `mail.dev` `mail.dev:8080`

