For a more current list of installation issues see our [Troubleshooting Guide](troubleshoot.txt)

## Problem in Step 4: 
After running the command `createdb shuttletracker`, the terminal returns the error `createdb: could not connect to database postgres: FATAL: role "<username>" does not exist`. It is due that adminstrator has not created a PostgreSQL user account for you. It can be fixed by 
* `psql -U postgres` in `terminal`
* `CREATE USER <username>;` in `postgres=#`
* `ALTER USER <username> SUPERUSER CREATEDB;` in `postgres=#`
After these three steps, you can confirm the resolved error by running `\du` in `postgres=#`.

## Problem in Linux/WSL Step 8: 
'sudo apt-get install nodejs' installs version 8.10.0, instead of the most recent version.
* Install n by running `sudo npm install -g n`
* Get the most recent version of node with `n stable`
* `sudo rm /usr/local/bin/node` to remove the old version of node
* the command `node -v` should now return the most recent version.
* if you get the error `Node Sass could not find a binding for your current environment: Linux 64-bit with Node.js 12.x` fix with `npm rebuild node-sass`


## Problem in Step 14: 
After installation of npx from browser, terminal gave error `no command npx found`
* One solution is to restart your computer

##Problem in Step 15: 
After running the go build, the terminal gave a $GOPATH not set error
* set the $PATH by running `export PATH=$PATH:/usr/local/go/bin`
* set the $GOPATH by running `export GOPATH=$HOME/...` with your path to the shuttletracker repository after the HOME/

## Go
- Make sure to try `echo $GOPATH` to confirm that Go has been added to your system path, If it returns a blank line, it didn't work. In this case use `sudo vim ~/.profile` press Capslock and then G to navigate to the bottom of the file and add the lines `export GOPATH=$HOME/work` and `export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin`. Use Shift + ZZ to save and exit. Restart your command prompt and confirm that `echo $GOPATH` now returns something.
  
 ## PostgreSQL
  -when you install, if it gives a message stating that it couldn't start the server use `sudo service postgresql start` before trying to create the database
  -if when running `createdb shuttletracker` you get an error about not being able to do this as root, follow theses steps to create a new linux super user: https://phoenixnap.com/kb/how-to-create-sudo-user-on-ubuntu
  -when changing the `postgres://user:password@localhost/shuttletracker?sslmode=disable` line in the conf file, you might be unsure of what the password is, in this case open postgreSQL using `sudo -u postgres psql postgres` and then `alter user postgres with password postgres`
  
  ## Node
-if you had to use n to get the correct version of Nodejs and get an error along the lines of `Node Sass could not find a binding for your current environment:` while trying to run `npx vue-cli-service build --mode development` use `npm rebuild node-sass` to correct it. This is likely to occur if you discovered the issue with Nodejs after running `npm install`
-if when running `npx vue-cli-service build --mode development` npx is an unknown command, it's because you have the wrong version of node installed. Follow the instructions on the readme for using n to corret this

## Npm
-issues here are likely due to an incorrect version of nodejs, so be sure to test that first
-Ignore the vulnerabilities `npm install` warns you about, currently not all of the current versions of libraries function properly so ('npm fix') will break stuff 


If you need a fresh start `sudo apt-get --purge remove PACKAGE_NAME` can be used to uninstall any of the above so that you can try the process again.