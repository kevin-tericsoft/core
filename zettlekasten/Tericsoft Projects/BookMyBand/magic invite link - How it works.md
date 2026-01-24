
it's a single-use, time-bound, cryptographically signed URL. We are using it to onboard a user. Different apps can implement this in different ways. Maybe there will be data already present, some may use to onboard the user without a password, etc. 

so in our case, the band owner, adds details about basic details about his members in a form and sends the invitation link. Those details are added to the backend with this token. And the details are picked up from there and pre-filled when the user comes to the website. 

we can encode additional context such as role, band, etc in the token. HOW?

So when the user clicks on the link, then we redirect the user to the website and call a certain endpoint, /verify 