
sudo autossh -M 0 -o "ServerAliveInterval 30" -o "ServerAliveCountMax 3" -i /home/matheusromeus/Downloads/STT.pem  ubuntu@3.111.129.11


**history**

entry point are the 3 bff services. those 3, according to with which user you made the call, it gets routed to the respective route (driver-bff, admin-bff, customer-bff).

websockets are different. as the client is connecting to the websocket server directly.

the bff services -> auth service (common) -> they call them as middleware

and then the main logic is all in daily-shuttle-service.

the three main servies, auth, master and daily-shuttle. auth and master accesses the master db and daily-shuttle accesess the daily_shuttle_db.


```
┌──────────────────────────────────────────────────────┐
│                  CLIENT LAYER                         │
│  (Web/Mobile Apps)                                    │
└────────────┬─────────────────────────────────┬───────┘
             │                                 │
             │ HTTP REST                       │ WebSocket
             ▼                                 ▼
    ┌────────────────┐                  ┌──────────────┐
    │   BFF LAYER    │                  │  websockets  │
    │  (Entry Point) │                  │   service    │
    ├────────────────┤                  │ (Independent)│
    │  admin-bff     │                  └───────┬──────┘
    │  customer-bff  │                          │
    │  driver-bff    │                          │
    └────────┬───────┘                          │
             │                                  │
             │ Middleware                       │
             ▼                                  │
    ┌────────────────┐                          │
    │  auth-service  │                          │
    └────────────────┘                          │
             │                                  │
             │                                  │
             ▼                                  │
    ┌──────────────────────────┐                │
    │   BACKEND SERVICES       │                │
    ├──────────────────────────┤                │
    │ daily-shuttle-service    │                │
    │ master-service           │                │
    └──────────┬───────────────┘                │
               │                                │
               │ Direct DB Access               │ Direct DB Access
               ▼                                ▼
    ┌──────────────────────────────────────────────────┐
    │              DATABASE LAYER                       │
    ├──────────────────────────────────────────────────┤
    │  daily_shuttle DB  │  master DB                  │
    └──────────────────────────────────────────────────┘
               ▲
               │ Direct DB Access
               │
    ┌──────────┴───────┐
    │   cron-jobs      │
    │  (Background)    │
    └──────────────────┘
```


**3 feedbacks**
need documentation of every project. so new onboarding can be faster.
write tests so that we can be sure that old features didn't break.
write swagger/postman. so less explicit communication b/w FE & BE needed.


2 different databases for each service. 
master-db & daily_shuttle_db


db relationships

**users** can create many **bookings**.
**users** can make many **payments**.
(bookings and payments one to one relation)

**users** have **user_profile**. 1-1, via foreign key.


domain 1: trips & routes

trip is a high level entity. -> connects route, driver, vehicle, bookings

routes - reusable travel path
- start place, end place (from cities table)

route_points - ordered stops for each route
- connected to route.
- and order of stops.

route_schedules - timing patterns for routes. so from point a to b, when all are the buses.
- connected to route
- start time and end time


---

ETMS - employee transportation management system

admin - creating, managing metadata
customers - who are booking
driver - to know their schedules

city -> areas -> points -> points connect to make a route -> every route has a slot (day & time) -> every slot (each drop/pickup) has ETA

daily planning is creating trips according to the routes that we create. by default when we create a route it's inactive. the cron job creates the trips.


city management
- areas
- routes
	route management
- drivers
- supervisors
fleet management
- vehicles
- seating management
user management
- supervisor
- super admin
- customer
booking manager
- managing bookings
support
- trip related
- non-trip related



daily planner
- creating trips, assigning drivers and trips
- plan is for a time period, in a city.
- should take the date the last plan ended.
- active routes from the selected city will be taken.
- only after trips can the routes be changed. when inactive should they be removed from the plan?
- is plan being saved in the db? the routes?




supervisors are for multiple cities
drivers are only for one city
fleet -> vehicle  -> only one city


non working days, trips wont be created for that day. the cron jobs wont run. 

they cant add data from their end.

city have areas, routes, suprevisors, drivers

route map not coming in booking manager

there's only sos alerts. no other alerts.

promotions are of 2 types
- clickable
- non-clickable

what is happening when promotions are clicked?

list of people that liked it.

5,10,20 - pass management
pass should be inactive after expiry date
more like bulk booking - for these many days according to pass from start to expiry date.

suggested routes - how is that working?

based on start location, shows which stop is near. where is that happening?

where is it checking which all seats are occupied for a certain trip?