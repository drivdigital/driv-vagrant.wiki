It's nice to have aliases, these are a few that we use to speed up development using vagrant:

- Pull vagrant and rename it to... `alias fresh='git clone https://github.com/drivdigital/driv-vagrant && mv driv-vagrant '`
- Start vagrant gegardless of state `alias vap='vagrant up --provision'`
- Show all vagrants active `alias vgs='vagrant global-status'`
- Delete the current vagrant `alias vd='vagrant destroy -f'`
- Restart vagrant, delete all changes`alias vdu='vd && vap'`
- Common spelling mistake `alias destory='destroy'`
- Overwrite databse with current database`alias savedb='vagrant ssh -c "cd /vagrant && ./save-db"'`
- Pull the `dev.sql` into the database `alias devdb='vagrant ssh -c "mysql -u root < /vagrant/config/dev.sql"'`
- Resolve crashed vagrant `alias ddos='vagrant ssh -c "sudo service apache2 restart && sudo service mysql start"'`
- Edit hosts file for development `alias hosts='sudo vim /etc/hosts'`

### Git related aliases

- Rename a repo `alias gitrename='gr set-url origin'`
- Add all modified files and commit `alias gac='ga -A && gc -m'`
- Cancel any changes made and pull from master `alias gup="git fetch --all && git reset --hard origin/master"`

### Vagrant

- Start the project, regardless of if it's shutdown or halted: `alias vup='vagrant up --provision'`
- Check if any other boxes are running: `alias vgs='vagrant global-status'`
- Reimport the `dev.sql` into the database: `alias devdb='vagrant ssh -c "mysql -u root < /vagrant/config/dev.sql"'`
- Save the current database to the config folder: `alias savedb='vagrant ssh -c "cd /vagrant && ./save-db"'`
