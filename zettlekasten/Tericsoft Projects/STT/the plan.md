probably should follow the same architecture as before, since it's not worth rewriting it. study the entire system like the bible. understand what approach it took, understand the domain, the pros and cons of the current approach, redesign it. find out what sticks and what doesn't. start with only small feature requests, not big architectural changes. even if he is a good software engineer. without giving him the full context, he will do something else. which may not align with the project domain or team goals.

1. write documentation of the project. backend first. then frontend. documentation will act like an entry document for the engineer. before contributing, they have to read this. it will explain the current architecture and the design decisions behind it.
2. write a postmortem of the project. this will go through the current architecture and talk about its pros and cons. if i was to redesign this, how would i have done it. my troubles getting into the project, architectural ambiguities, and failures. and how could i improve it? not just the code & architecture but also the processes.
3. mastering fastapi and implementing best practices.


nobody understands the project at an architectural level.

refer the .cursor/plans/ for some extra info.



how to start thinking about security? backend + frontend
enforcing one coding style in the project - linters & formatters
understanding frameworks. 
postmortem of projects
documentation of projects
	API documentation
	Product documentation
	System architecture docs
	Deployment docs, Ops Docs

every major architectural decision has to be documented. the what, why and how behind it.


![[Pasted image 20251110131556.png]]
sphinx + read the docs

check payment in dev.
what endpoint is giving the payment id?
notifications in dev, with trip started in de