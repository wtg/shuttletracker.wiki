# Not Currently supported

Note to future devs: with the addition of the shuttle spoofer, the following instructions for Docker are no longer functional. It's possible that the only change necessary is to remove the spoofer folders from the docker ignore file (the docker ignore file is currently set to auto ignore everything unless an exception is made), however this is currently untested.


# Installing Shuttle Tracker with Docker
(Docker installation instructions adapted with love from [Yacs](https://yacs.io/#/contributors/installing_docker?id=system-setup))

## Docker Installation

### macOS/Windows
Install [Docker Desktop for macOS](https://hub.docker.com/editions/community/docker-ce-desktop-mac) or [Docker Desktop for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows). In order to download, you are required to create a free account on Docker's website. Once installed, you must launch the Docker Desktop app in order to use Docker within Terminal. Docker is now fully setup and ready to use!

### Linux
Open a new terminal session.  Run the following command to install Docker:

```
curl -fsSL get.docker.com | sudo sh
```
Once installed, run the following command to enable Docker under your user account:

```
sudo usermod -aG docker $USER
```

After enabling your user account, logout and log back in for the changes to take affect.  Then run the following command to install Docker Compose:

```
sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose && sudo chmod +x /usr/local/bin/docker-compose
```

Docker is now fully setup and ready to use!

## Installing Postgres
**Important Notes:** Postgres must be run through a terminal session, i.e. not through a graphical application that runs Postgres on its own.  Otherwise, Docker will be unable to connect to the Postgres server.

If you don't have Postgres installed, see [README.md](https://github.com/wtg/shuttletracker/blob/master/README.md) at the root of the Shuttle Tracker directory for instructions on how to install it.
* For Linux/WSL users, see instructions 3-4.
* For macOS users, see instruction 3.
* For Windows users, see instruction 6.

## Installing Shuttle Tracker with Docker
1. Clone or download the Shuttle Tracker repository to your local machine
2. If using Docker Desktop, be sure the application is open so that you have access to Docker commands via terminal.
3. Open a new terminal session and navigate to the Shuttle Tracker root directory
4. Run the following command to download Shuttle Tracker dependencies and compile files:

```
docker build -t shuttletracker .
```

5. Run the following command to start Shuttle Tracker:

```
docker run shuttletracker
```

## Notes for macOS
- If Docker is having trouble connecting to the Postgres database, try using `host.docker.internal` instead of `localhost` in the Postgres URL in the config file. 
- If your browser is unable to find the server when navigating to `localhost:8080`, try starting Shuttle Tracker with `docker run -p 8080:8080 shuttletracker`.
- If your browser indicates that the connection was unexpectedly dropped when navigating to `localhost:8080`, try using `0.0.0.0:8080` for the listen URL in the config file.