
booking manager shows trips
route management shows the routes
daily planner shows the route schedule

- routes - Route definitions (start/end points, fare, operating days)
- route_points - Pickup/drop points along routes (daily_shuttle only)
- route_slots - Time slots for routes (e.g., morning, afternoon)
- route_slot_timings - Timing for each route point per slot
- daily_planner - Planner for route schedules
- route_schedule - Scheduled routes with vehicle/driver assignments

- trip_waypoints - Actual waypoint tracking during trips
- trips - Individual trip instances - of that entire bus trip (from start to finish)


route_points become trip_waypoints when they become part of a trip.

route_slot_timings = route_slots + route_points

route schedule = route_slot_timings + driver + vehicle


we add routes in route management.
then we add them in the daily planner. 
in daily planner, route becomes route schedule.
and that route will get a time slot assigned to it, and every route_point will have route slots_timings
so from the effective date of the route till the end of the daily planner, trips will be created.

so the regular trip or initate trip should take the later start date between effective date and daily planner start date and till the end of daily planner.


**trips should only be created if trip waypoints are defined.**


3 people at the same time. doing things.

fix race conditions.

|   |
|---|
|payment status in terminated state.|
|toast message - token fetched successfully should be location fetched successfully|
|video thumbnails not fetched|
|select from map, in find routes, the location is fetched but the pin is not shown|
|find routes, source and destination should not be same|
|if i have to change the location, then i have to manually backspace|