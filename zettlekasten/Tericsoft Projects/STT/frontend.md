
react is unopinianated. hence its the best framework to BYOA (bring our own architecture). like how express works. 

layered architecture
- horizontal layers
- each with its own responsibilities, boundaries and rules

**LAYERS**

1. atomic UI layer (buttons, inputs, icons)
	- design system - tokens, variables and everything as a theme
	- accessibility
	- basic layout, display and interaction components
	- test UI components in isolation (storybook or unit tests)
	- important for consistent UI/UX
	- fast and safe restyling
	- publish component library as a standaone npm package
	- no business logic at all
	- use an open source component library (radix, mui etc.) or build one custom
2. Composed UI (feature specific, or reusable groupings of 1.)
	- complete user flows like forms, modals, feature interactions
	- create partial flows to reuse across multiple features
	- apply responsive layout rules at a feature level
	- connect to service layer for data and state
	- supports feature flags and A/B testing
	- Each user flow is supposed to be a self contained react component
		- Follow ActionSubject naming pattern - EditProfile, SubmitInvoice
	- Fetch or derive data from hooks and not props
	- Props should only be used for controlling visibility, deep link state from parents
3. App View layer ( full page layouts or routed screens)
	- Define Routes to application level views
	- each view is composed of one or more user flows
	- can support microfrontend architecture
	- access global state or routing data via hooks
	- keep views as pure react components without prop APIs
4. Global UI (context aware like modals, toasts, theme providers)
	- UI for global functionality like navigation, auth, notifications
	- integrate with global services like session, theming or flags
	- you can design it to be according to your brand
5. Service layer (data fetching, caching, API orchestration)
	- integrate with backend APIs and data services
	- cache API data when needed
	- integrate with browser or device capabilities
	- provide data and side effects to user flow, view and global UI
	- use data fetching libraries like react-query or SWR
	- use state management libraries to manage shared service state
	- wrap external integrations and side effects in custom react hooks