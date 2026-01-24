
features left
- [ ] email with otp while loggin in after member invitation
- [ ] email trigger on not responded messages, if message not read and sent time was > 15 minutes
- [x] notification system
- [x] what are the band/club members supposed to do? **for now only onboarding is done**
- [ ] sms (need creds)
	- [ ] phone otp on login or registration

design left
- [ ] are video and image uploads working everywhere?
- [ ] adding restrictions on image uploads
- [ ] show verified badge everywhere
- [ ] lean out the entire system and take good UX and UI decisions
- [ ] redesign the entire landing page and admin portal again
- [ ] more images on landing page
- [ ] calendar view, map view of band schedules and performances
- [ ] a flash of band onboarding is coming up when user is registering
- [ ] add toast messages and modals wherver necessary

videos and images have to uploaded to s3, embed as iframes. progressive download. for videos.

we have extra bg workers in /workers make sure those are running in prod too
add the extra env variables

aws password for BMB
Rockstar@1997#


profile can look like the public view 