# Back End

GoDoc provides an easy way to view documentation for Shuttle Tracker's backend. It's always up to date with the latest commits on GitHub.

[All Shuttle Tracker GoDocs](https://godoc.org/github.com/wtg/shuttletracker)

## API
API is responsible for configuring handlers for HTTP endpoints.

[API GoDoc](https://godoc.org/github.com/wtg/shuttletracker/api)

## Auth
Represents an authentication service for login.

[Auth GoDoc](https://godoc.org/github.com/wtg/shuttletracker/auth)

## Config
The global configuration structure.

[Config GoDoc](https://godoc.org/github.com/wtg/shuttletracker/config)

## Postgres
PostgreSQL is the database Shuttle Tracker uses to hold data for shuttles, stops, routes, etc. Shuttle Tracker has many functions that interface with Postgres to add and remove objects within its database.

[Postgres GoDoc](https://godoc.org/github.com/wtg/shuttletracker/postgres)

## Updater
The updater retrieves information from the iTRAK data feed as it is sent.

[Updater GoDoc](https://godoc.org/github.com/wtg/shuttletracker/updater)

## Spoofer
The spoofer, when enabled in the config, will periodically create fake updates that simulate real shuttle movement. It can be used to test Shuttle Tracker when no shuttles are running.

[Spoofer GoDoc](https://godoc.org/github.com/wtg/shuttletracker/spoofer)

## ETA
ETAs are created by calculating the time, in minutes, that it will take a shuttle to arrive at the nearest stop to a user. This ETA is then displayed to the user.

[ETA GoDoc](https://godoc.org/github.com/wtg/shuttletracker/eta)
