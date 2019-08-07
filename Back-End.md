# Go Docs

GoDoc provides an easy way to view documentation for ShuttleTracker and is always up to date with the latest github commits.

[Shuttle Tracker Go Docs](https://godoc.org/github.com/wtg/shuttletracker)

## API
API is responsible for configuring handlers for HTTP endpoints.

[Shuttle Tracker API](https://godoc.org/github.com/wtg/shuttletracker/api)

## Auth
Represents an authentication service for login.

[Shuttle Tracker Auth](https://godoc.org/github.com/wtg/shuttletracker/auth)

## Config
Config is the global configuration structure.

[Shuttle Tracker Config](https://godoc.org/github.com/wtg/shuttletracker/config)

## Postgres
PostgreSQL is the database Shuttle Tracker uses to hold data on shuttles, stops, routes, etc.
Shuttle Tracker has many functions that interface with postgres to add and remove objects within its database.

[Shuttle Tracker Postgres](https://godoc.org/github.com/wtg/shuttletracker/postgres)

## Updater
Shuttle Tracker updater retrieves information from the iTRAK data feed.

[Shuttle Tracker Updater](https://godoc.org/github.com/wtg/shuttletracker/updater)

# Docs

## ETA
Shuttle Tracker handles expected time of arrival by calculating the time, in minutes, that it will take a shuttle to arrive at the nearest stop to a user. It informs the user of the upcoming arrival time.

[ETA Github](https://github.com/wtg/shuttletracker/blob/master/eta/eta.go)

## Updater
Updater is responsible for many aspects of the shuttle trackers front end. Updater pushes changes in vehicle location, etas, etc.

[Updater](https://github.com/wtg/shuttletracker/blob/master/updater/updater.go)

## Auth
Authentication for accessing the Shuttle Tracker Admin Panel. Authentication is handled through CAS and Shuttle Tracker checks if the authentication was valid or not, similar to a captcha. 

[Auth](https://github.com/wtg/shuttletracker/tree/master/auth)