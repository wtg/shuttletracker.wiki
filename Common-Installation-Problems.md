Problem in Step 4: After running the command `createdb shuttletracker`, the terminal returns the error `createdb: could not connect to database postgres: FATAL: role "<username>" does not exist`. It is due that adminstrator has not created a PostgreSQL user account for you. It can be fixed by 
* `psql -U postgres` in `terminal`
* `CREATE USER <username>;` in `postgres=#`
* `ALTER USER <username> SUPERUSER CREATEDB;` in `postgres=#`
After these three steps, you can confirm the resolved error by running `\du` in `postgres=#`.

Problem in Step 14: After installation of npx from browser, terminal gave error 'no command npx found'
* One solution is to restart your computer

Problem in Step 14: After running the given command, the terminal gave three "not found" errors, and one syntax error

Problem in Step 15: After running the go build, the terminal gave a $GOPATH not set error
* set the $PATH by running 'export PATH=$PATH:/usr/local/go/bin'
* set the $GOPATH by running 'export GOPATH=$HOME/...' with your path to the shuttletracker repository after the HOME/

