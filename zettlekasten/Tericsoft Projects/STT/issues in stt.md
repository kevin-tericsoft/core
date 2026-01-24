if booking status is going to completed

frontend should send cancelled and call a new initiation (edge case in payments)

test db is updated. how can we clone to prod database. initialising it. 


pass_master
1	5-Ride Pass	one_way	10.00	5	Great for occasional riders who still want a deal.	0	2025-11-14 13:59:40.787 +0530	2025-11-14 13:59:40.787 +0530	20
2	10-Ride Pass	one_way	20.00	10	Perfect for your daily commutes.	0	2025-11-14 14:00:25.727 +0530	2025-11-14 14:00:25.727 +0530	20
3	20-Ride Pass	one_way	30.00	20	Lock in the lowest price and ride more for less.	0	2025-11-14 14:01:23.406 +0530	2025-11-14 14:01:23.406 +0530	20
4	5-Ride Pass	two_way	15.00	5	Great for occasional riders who still want a deal.	0	2025-11-14 14:02:31.995 +0530	2025-11-14 14:02:31.995 +0530	20
5	10-Ride Pass	two_way	25.00	10	Perfect for your daily commutes.	0	2025-11-14 14:03:12.290 +0530	2025-11-14 14:03:12.290 +0530	20
6	20-Ride Pass	two_way	35.00	35	Lock in the lowest price and ride more for less.	0	2025-11-14 14:05:29.110 +0530	2025-11-14 14:05:29.110 +0530	20

faq
3	daily_shuttle	SRT Travels – Purpose and Use	SRT Travels is used to provide safe, reliable, and convenient transportation services for passengers. It allows users to book rides, track drivers, view routes, manage schedules, and travel comfortably between different locations. The system helps both passengers and administrators by simplifying ride booking, route management, and daily travel operations.	3		2025-11-14 08:52:46.177	2025-11-14 08:52:46.177
2	daily_shuttle	How do I book the ride?	To book a ride, the user logs into the application, enters the pickup and drop-off locations, selects the preferred ride type, and chooses the ride time. After reviewing the fare details, the user confirms the booking. Once the ride is assigned, the user can track the driver in real time, complete the payment after the trip, and provide a rating for the overall experience.	3	3	2025-11-14 08:51:28.754	2025-11-19 05:46:18.260



seating_layout
1	36 seats - Config. 1	daily_shuttle	[{"row": 1, "type": "front", "count": 3, "seats": [{"seat": "1", "type": "window", "side": "left"}, {"seat": "2", "type": "aisle", "side": "right"}, {"seat": "3", "type": "window", "side": "right"}]}, {"row": 2, "type": "standard", "count": 4, "seats": [{"seat": "4", "type": "window", "side": "left"}, {"seat": "5", "type": "aisle", "side": "left"}, {"seat": "6", "type": "aisle", "side": "right"}, {"seat": "7", "type": "window", "side": "right"}]}, {"row": 3, "type": "standard", "count": 4, "seats": [{"seat": "8", "type": "window", "side": "left"}, {"seat": "9", "type": "aisle", "side": "left"}, {"seat": "10", "type": "aisle", "side": "right"}, {"seat": "11", "type": "window", "side": "right"}]}, {"row": 4, "type": "standard", "count": 4, "seats": [{"seat": "12", "type": "window", "side": "left"}, {"seat": "13", "type": "aisle", "side": "left"}, {"seat": "14", "type": "aisle", "side": "right"}, {"seat": "15", "type": "window", "side": "right"}]}, {"row": 5, "type": "standard", "count": 4, "seats": [{"seat": "16", "type": "window", "side": "left"}, {"seat": "17", "type": "aisle", "side": "left"}, {"seat": "18", "type": "aisle", "side": "right"}, {"seat": "19", "type": "window", "side": "right"}]}, {"row": 6, "type": "standard", "count": 4, "seats": [{"seat": "20", "type": "window", "side": "left"}, {"seat": "21", "type": "aisle", "side": "left"}, {"seat": "22", "type": "aisle", "side": "right"}, {"seat": "23", "type": "window", "side": "right"}]}, {"row": 7, "type": "standard", "count": 4, "seats": [{"seat": "24", "type": "window", "side": "left"}, {"seat": "25", "type": "aisle", "side": "left"}, {"seat": "26", "type": "aisle", "side": "right"}, {"seat": "27", "type": "window", "side": "right"}]}, {"row": 8, "type": "standard", "count": 4, "seats": [{"seat": "28", "type": "window", "side": "left"}, {"seat": "29", "type": "aisle", "side": "left"}, {"seat": "30", "type": "aisle", "side": "right"}, {"seat": "31", "type": "window", "side": "right"}]}, {"row": 9, "type": "last", "count": 5, "seats": [{"seat": "32", "type": "window", "side": "left"}, {"seat": "33", "type": "aisle", "side": "left"}, {"seat": "34", "type": "center", "side": "center"}, {"seat": "35", "type": "aisle", "side": "right"}, {"seat": "36", "type": "window", "side": "right"}]}]	36	9	4	vehicles/seatinglayout/36seats.png
2	40 seats - Config. 1	daily_shuttle	"[
  {
    "row": 1,
    "type": "front",
    "count": 3,
    "seats": [
      { "seat": "1", "type": "window", "side": "left" },
      { "seat": "2", "type": "aisle", "side": "right" },
      { "seat": "3", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 2,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "4", "type": "window", "side": "left" },
      { "seat": "5", "type": "aisle", "side": "left" },
      { "seat": "6", "type": "aisle", "side": "right" },
      { "seat": "7", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 3,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "8", "type": "window", "side": "left" },
      { "seat": "9", "type": "aisle", "side": "left" },
      { "seat": "10", "type": "aisle", "side": "right" },
      { "seat": "11", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 4,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "12", "type": "window", "side": "left" },
      { "seat": "13", "type": "aisle", "side": "left" },
      { "seat": "14", "type": "aisle", "side": "right" },
      { "seat": "15", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 5,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "16", "type": "window", "side": "left" },
      { "seat": "17", "type": "aisle", "side": "left" },
      { "seat": "18", "type": "aisle", "side": "right" },
      { "seat": "19", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 6,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "20", "type": "window", "side": "left" },
      { "seat": "21", "type": "aisle", "side": "left" },
      { "seat": "22", "type": "aisle", "side": "right" },
      { "seat": "23", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 7,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "24", "type": "window", "side": "left" },
      { "seat": "25", "type": "aisle", "side": "left" },
      { "seat": "26", "type": "aisle", "side": "right" },
      { "seat": "27", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 8,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "28", "type": "window", "side": "left" },
      { "seat": "29", "type": "aisle", "side": "left" },
      { "seat": "30", "type": "aisle", "side": "right" },
      { "seat": "31", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 9,
    "type": "standard",
    "count": 4,
    "seats": [
      { "seat": "32", "type": "window", "side": "left" },
      { "seat": "33", "type": "aisle", "side": "left" },
      { "seat": "34", "type": "aisle", "side": "right" },
      { "seat": "35", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 10,
    "type": "last",
    "count": 5,
    "seats": [
      { "seat": "36", "type": "window", "side": "left" },
      { "seat": "37", "type": "aisle", "side": "left" },
      { "seat": "38", "type": "center", "side": "center" },
      { "seat": "39", "type": "aisle", "side": "right" },
      { "seat": "40", "type": "window", "side": "right" }
    ]
  }
]"	40	10	4	vehicles/seatinglayout/40seats.png
3	21 seats - Config. 1	daily_shuttle	"[
  {
    "row": 1,
    "type": "front",
    "count": 2,
    "seats": [
      { "seat": "1", "type": "aisle", "side": "right" },
      { "seat": "2", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 2,
    "type": "standard",
    "count": 3,
    "seats": [
      { "seat": "3", "type": "window", "side": "left" },
      { "seat": "4", "type": "aisle", "side": "right" },
      { "seat": "5", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 3,
    "type": "standard",
    "count": 3,
    "seats": [
      { "seat": "6", "type": "window", "side": "left" },
      { "seat": "7", "type": "aisle", "side": "right" },
      { "seat": "8", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 4,
    "type": "standard",
    "count": 3,
    "seats": [
      { "seat": "9", "type": "window", "side": "left" },
      { "seat": "10", "type": "aisle", "side": "right" },
      { "seat": "11", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 5,
    "type": "standard",
    "count": 3,
    "seats": [
      { "seat": "12", "type": "window", "side": "left" },
      { "seat": "13", "type": "aisle", "side": "right" },
      { "seat": "14", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 6,
    "type": "standard",
    "count": 3,
    "seats": [
      { "seat": "15", "type": "window", "side": "left" },
      { "seat": "16", "type": "aisle", "side": "right" },
      { "seat": "17", "type": "window", "side": "right" }
    ]
  },
  {
    "row": 7,
    "type": "last",
    "count": 4,
    "seats": [
      { "seat": "18", "type": "window", "side": "left" },
      { "seat": "19", "type": "aisle", "side": "left" },
      { "seat": "20", "type": "aisle", "side": "right" },
      { "seat": "21", "type": "window", "side": "right" }
    ]
  }
]"	21	7	3	vehicles/seatinglayout/21seats.png



INSERT INTO public.telematic_devices
(id, "name", is_active, created_at, updated_at)
VALUES
(1, 'Aditi', true, '2025-11-07 11:29:21.057+05:30', '2025-11-07 11:29:21.057+05:30'),
(2, 'MMI', true, '2025-11-07 11:32:10.796+05:30', '2025-11-07 11:32:10.796+05:30'),
(3, 'Fleetex', true, '2025-11-07 11:32:28.036+05:30', '2025-11-07 11:32:28.036+05:30'),
(4, 'Intellicar', true, '2025-11-07 11:32:42.713+05:30', '2025-11-07 11:32:42.713+05:30'),
(5, 'AIS', true, '2025-11-07 11:32:56.283+05:30', '2025-11-07 11:32:56.283+05:30'),
(6, 'JAYA', true, '2025-11-07 11:33:11.817+05:30', '2025-11-07 11:33:11.817+05:30');



video_guide
2	daily_shuttle	What is the change in SRT	MicrosoftTeams-video.mp4	help/video-guide/20251119093559_MicrosoftTeams-video.mp4	3	3	2025-11-19 09:35:59.508	2026-01-04 14:57:24.759	banner_Banner.png	help/video-guide/20251119093559_banner_Banner.png
3	daily_shuttle	ReserveNow Hotelll	iScreen-Shoter-20251224123601539.mp4	help/video-guide/20260102111247_iScreen-Shoter-20251224123601539.mp4	3	3	2026-01-02 11:12:47.510	2026-01-04 14:57:33.655	bakery.jpg	help/video-guide/20260102111247_bakery.jpg

INSERT INTO public.video_guide
(
  id,
  business_model,
  title,
  video_name,
  video_s3_path,
  added_by,
  updated_by,
  created_at,
  updated_at,
  image_name,
  image_s3_path
)
VALUES
(
  2,
  'daily_shuttle',
  'What is the change in SRT',
  'MicrosoftTeams-video.mp4',
  'help/video-guide/20251119093559_MicrosoftTeams-video.mp4',
  3,
  3,
  '2025-11-19 09:35:59.508',
  '2026-01-04 14:57:24.759',
  'banner_Banner.png',
  'help/video-guide/20251119093559_banner_Banner.png'
),
(
  3,
  'daily_shuttle',
  'ReserveNow Hotelll',
  'iScreen-Shoter-20251224123601539.mp4',
  'help/video-guide/20260102111247_iScreen-Shoter-20251224123601539.mp4',
  3,
  3,
  '2026-01-02 11:12:47.510',
  '2026-01-04 14:57:33.655',
  'bakery.jpg',
  'help/video-guide/20260102111247_bakery.jpg'
);


- [ ] race condition for bookings
- [ ] payment status in terminated state and displaying with transaction ID
- [ ] one stop before notification is not coming
- [ ] tell shiva to upadate tmepltae id in prod