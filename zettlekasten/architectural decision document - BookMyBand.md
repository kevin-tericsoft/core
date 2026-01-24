
1. should we keep all the users in one table or should we keep bands, clubs, fans, separate?
	- always one table. bands, fans, clubs are entities. they are made up from the users table. so only one table _users_.
2. why a monolith instead of a microservice?
	- 

![[Pasted image 20251215163800.png]]

Create reusable dependencies:

`require_auth() require_role("ADMIN") require_band_owner(band_id)`

Even if unused initially.

themes colors, ideate on themes
