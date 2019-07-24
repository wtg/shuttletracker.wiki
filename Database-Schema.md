## Diagram

[![shuttletracker-database-diagram.png](https://i.postimg.cc/bNPqTK5k/shuttletracker-database-diagram.png)](https://postimg.cc/Thk82Hf3)

## Tables

### locations
[column info here]

### messages
[column info here]

### route_schedules
[column info here]

### routes
[column info here]

### routes_stops
[column info here]

### stops
[column info here]

### users
* id: An identification number associated with each admin user registered with Shuttle Tracker
* username: The username used by the admin to login and access the administration panel

### vehicles
* id: An identification number associated with each vehicle being tracked by Shuttle Tracker
* name: The name of the vehicle seen by users within Shuttle Tracker
* created: The date/time the vehicle was added to Shuttle Tracker
* updated: The date/time the vehicle was last updated within Shuttle Tracker
* enabled: A boolean dictating whether or not a vehicle should be shown/tracked by Shuttle Tracker
* tracker_id: An identification number associated with the tracker installed within each vehicle