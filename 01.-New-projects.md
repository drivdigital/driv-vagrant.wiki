1. Create a customer folder (optional) `mkdir vagrant && cd vagrant`

2. Clone Vagrant into this folder: `git clone https://github.com/drivdigital/driv-vagrant .`

> If this is the first time installing vagrant, you'll need to add your first 'box' so you can see your website, you can do this by running: `vagrant box add http://drivdi-301.rask1.raskesider.no/vagrant/driv.box` in your vagrant project

3. Create a new subfolder for vagrant folder, this folder should have the same name as a dev URL (eg website.dev) `mkdir website.dev`

4. Make sure /etc/hosts is writeable `sudo chmod 777 /etc/hosts`
4.1 (Alternative)  Enter the host file via terminal command: `sudo vim /etc/hosts`
	- Entering the Insert mode, command: `i`
	- Add dev URL for customer list that appears `127.0.0.1      website.dev`
	- Exiting the insert-mode by pressing `ESC`
	- Save and exit the host file, command: `:wq!`

5. Start Vagrant, command: `vagrant up`

6. Go to browser and visit the URL with the dev port 8080: `http://website.dev:8080`

7. Install WordPress site as usual.

8. At the end of the working day, save the database if you want to take care of this, the command: `vagrant ssh -c "cd /vagrant && ./save-db"`

9. To stop the vagrant, use `vagrant halt`. If you don't stop it, the next time your use `vagrant up` you should provision with `vagrant up --provision`

> **Note:** If using `wp-cli` to manage this wordpress install, you must do so by running `vagrant ssh`, `cd website.dev` then run `wp` commands
