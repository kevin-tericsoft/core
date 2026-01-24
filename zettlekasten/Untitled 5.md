```json
individual sos alert
{
  "type": "sos_alert",
  "alert_id": 123,
  "trip_id": 456,
  "reported_by": "customer" | "driver",
  "user_id": 789,
  "alert_type": "medical_emergency",
  "description": "SOS Alert triggered by customer",
  "is_resolved": false,
  "timestamp": "2024-01-15T10:30:00.000000",
  "trip_data": {
    "trip_id": 456,
    "driver": {
      "id": 789,
      "name": "Driver Name",
      "phone_number": "+1234567890"
    },
    "status": "in_progress",
    "current_location": {
      "latitude": 40.7128,
      "longitude": -74.0060,
      "bus_angle": 45.5,
      "timestamp": "2024-01-15T10:30:00.000000"
    },
    "vehicle_number": "ABC123",
    "has_sos_alert": true
  },
  "customer": {
    "id": 101,
    "email": "customer@example.com",
    "is_active": true,
    "business_model": "daily_shuttle",
    "name": "Customer Name",
    "contact_number": "+1234567890",
    "seat_number": 5
  } | null,
  "driver": {
    "id": 789,
    "name": "Driver Name",
    "email": "driver@example.com",
    "is_active": true,
    "business_model": "daily_shuttle",
    "contact_number": "+1234567890"
  } | null,
  "route": { /* route details object */ } | null
}
```

```json

sos alert in admin_connection_data

{
  "alert_id": 123,
  "trip_id": 456,
  "reported_by": "customer" | "driver",
  "user_id": 789,
  "customer": {
    "id": 101,
    "name": "Customer Name",
    "code": 10000015,
    "email": "customer@example.com",
    "contact_number": "+1234567890",
    "is_active": true,
    "seat_number": 2  // only if customer
  },
  "alert_type": "medical_emergency",
  "is_resolved": false,
  "description": "SOS Alert triggered by customer",
  "created_at": "2024-01-15T10:30:00.000000",
  "trip_details": {
    "trip_id": 456,
    "status": "in_progress",
    "vehicle_id": 11,
    "driver": {
      "id": 789,
      "name": "Driver Name",
      "phone_number": "+1234567890"
    }
  },
  "route": { /* route details object */ } | null
}
```



rename trip_details to trip_data
only route.name
```json
{

"type": "admin_connection_data",

"trips": [

{

"trip_id": 2170,

"driver": {

"id": 9,

"name": "Rakesh",

"phone_number": "7886766755"

},

"vehicle_id": 8,

"status": "in_progress",

"current_location": {

"latitude": 17.36846,

"longitude": 78.532327,

"bus_angle": null,

"timestamp": "2026-01-18T14:53:36.795000"

},

"vehicle_number": "TS16AB1234",

"has_sos_alert": true

}

],

"sos_alerts": [

{

"alert_id": 289,

"trip_id": 2170,

"reported_by": "driver",

"user_id": 9,

"user_details": null,

"alert_type": "vehicle_breakdown",

"is_resolved": false,

"description": "SOS Alert triggered by driver",

"created_at": "2026-01-18T14:28:41.383477+00:00",

"trip_data": {

"trip_id": 2170,

"status": "in_progress",

"vehicle_id": 8,

"driver": {

"id": 9,

"name": "Rakesh",

"phone_number": "7886766755"

}

},

"route": {

"id": 9,

"name": "Malakpet to LBNagar"

}

},

{

"alert_id": 290,

"trip_id": 2170,

"reported_by": "customer",

"user_id": 16,

"user_details": {

"id": 16,

"name": "Ranadheer Durgi ",

"code": 10000015,

"email": "ranadurgi3@gmail.com",

"contact_number": "9963883545",

"is_active": true,

"seat_number": 2

},

"alert_type": "medical_emergency",

"is_resolved": false,

"description": "SOS Alert triggered by customer",

"created_at": "2026-01-18T14:46:14.081293+00:00",

"trip_data": {

"trip_id": 2170,

"status": "in_progress",

"vehicle_id": 8,

"driver": {

"id": 9,

"name": "Rakesh",

"phone_number": "7886766755"

}

},

"route": {

"id": 9,

"name": "Malakpet to LBNagar"

}

},

{

"alert_id": 292,

"trip_id": 2170,

"reported_by": "customer",

"user_id": 16,

"user_details": {

"id": 16,

"name": "Ranadheer Durgi ",

"code": 10000015,

"email": "ranadurgi3@gmail.com",

"contact_number": "9963883545",

"is_active": true,

"seat_number": 2

},

"alert_type": "medical_emergency",

"is_resolved": false,

"description": "SOS Alert triggered by customer",

"created_at": "2026-01-18T14:49:15.347254+00:00",

"trip_data": {

"trip_id": 2170,

"status": "in_progress",

"vehicle_id": 8,

"driver": {

"id": 9,

"name": "Rakesh",

"phone_number": "7886766755"

}

},

"route": {

"id": 9,

"name": "Malakpet to LBNagar"

}

},

{

"alert_id": 293,

"trip_id": 2170,

"reported_by": "customer",

"user_id": 16,

"user_details": {

"id": 16,

"name": "Ranadheer Durgi ",

"code": 10000015,

"email": "ranadurgi3@gmail.com",

"contact_number": "9963883545",

"is_active": true,

"seat_number": 2

},

"alert_type": "medical_emergency",

"is_resolved": false,

"description": "SOS Alert triggered by customer",

"created_at": "2026-01-18T14:51:17.021581+00:00",

"trip_data": {

"trip_id": 2170,

"status": "in_progress",

"vehicle_id": 8,

"driver": {

"id": 9,

"name": "Rakesh",

"phone_number": "7886766755"

}

},

"route": {

"id": 9,

"name": "Malakpet to LBNagar"

}

}

]

}
```