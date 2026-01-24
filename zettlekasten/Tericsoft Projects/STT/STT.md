main parts

admin & supervisors web app
driver mobile app
customers mobile app

this app works in multiple cities.
so how does the multi-city work in each app?
- the admin can see all the cities.
- the supervisor can only access few of the cities, the admin assigns them to.
- the driver is part of only one city.
- the customer can select any city.


every city has areas. every area can have multiple service points.
these points join together to form a route.

these routes, have different schedules (timings). same route, has a service running at 7 am and 9pm.

and for each schedule, a driver and a vehicle has to be assigned.

after it's assigned. it formally becomes a trip.

and customers can book trips.


so admin creates routes -> assign drivers & vehicles -> trips are generated -> customers book them -> trip is executed -> can live track the trip

daily planner is a window of time. like from jan 1 - jan 20. it takes the routes and maps it to certain drivers and vehicles in that period of time. 

what are trip waypoints? how the trip actually happened.

for admins, we don't have to change anything. but if the admin asks for, they need to get data filtered by each city.

for supervisors, they should see only data for those cities they are assigned to. should they be completely barred from giving access?

for drivers, every api call will have to be filtered according to their city

for customers, it's dynamic. the client has to give you the city id, and all the api calls will be accordingly filtered.


- **Admins:** Full access by default. Apply city filter only on request.
- **Supervisors:** Auto-filter by assigned city set. No cross-city access.
- **Drivers:** All queries auto-filtered by their current city_id.
- **Customers:** City context passed in request; backend filters accordingly.

