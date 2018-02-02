It's a work in progress but hopefully this will help us to pave the way forward!

**Map-E app project summary**

The existing Google maps offline experience is delivered via a native app that requires users to download and save map data in order to function offline. 

We will be taking a different strategy.

To put it simply, we are going to download the data in the background in smaller bits and pieces to accomplish the same result without requiring the user to actively download and save maps. 

The goal – Build a progressive web app(PWA) to pro-actively store relevant data utilizing.
    • service workers
    • caching
    • indexDB
    • local storage 
Make the experience between online and offline feel seamless.

**What is our Minimum Viable Product (MVP)?**
    • A client app that can display a map, fetch a set of directions, and cache/store these items for offline usage. 
    • A back end API able to authenticate a user, fetch Google Maps API data, and server static assets to the client.

To deliver this MVP(minimum viable product) the client app will need - 
    • Main App component
    • Nav component
    • Map component
    • Search component
    • Favorites component
    • Profile component
    • Directions component
    • Sign up / Sign in component
    • A service worker and caching strategy

To deliver this MVP(minimum viable product) the back end API will need - 
    • Restful API serving over https
    • Users Resource
    • Maps, Directions, & Geolocation Resources providing connections to Google APIs

Google APIs
    • geolocation
    • maps
    • directions
    • places(for features updates not required for MVP)

Style Guides
    • AirBnB
    • Udacity - beginners guides

Teams
    • Back End API Server
    • Front End App
    • Design
    • Testing QA


**High Level Overview of Project Road Map** //make into chart or graphic

1-17–18 – Project announced on Forum & Slack

1-24-18 – Basic Client app and RestAPI set up

1-31-18 – RestAPI Resources Skeleton in place – Wire frames, Mockups & logos first draft complete

2-7-18 – Client app Skeleton& JWT authentication on RestAPI, Polish up UI/UX - Design drafts

2-14-18 – Hook in API resources to Google API - Display maps & fetch directions on client

2-21-18 – Connect up user Auth to API and Display user specific content on client

2-28-18 – Soft launch MVP – Test Deployment of MVP – F & F reviews

3-7-18 – MVP reviews assessment and system Refactoring

3-14-18 – Feature upgrades, favorites, places

3-21-18 – Test and Refactor features

3-28-18 – Cross your fingers we’re going live!

**Detailed Project Road Map**

Deliverables | Resources | Milestones | Deadlines
-- | -- | -- | --
Express API Server | Back End Team | Hello World | 1-31-18
JWT authentication | Back End Team | Working authentication and protected routes | 2-7-18
Logo/name Assets | Design Team | All necessary versions  ready to use as static assets | 2-7-18
Preact Scratch Build | Front End Team | Replace Preact-cli with custom build | 2-4-18
Docker image | Back End Team | Cross platform simple deployment | 2-7-18
App Skeleton | Front End Team | Browse-able Skeleton with dummy data | 2-7-18
Google API resource | Back End Team | MVP api resource serve static to front end | 2-14-18
User Profile | Design/Front End teams | Complete views login sign up connect to users resource on API | 2-21-18
Maps Component | Front/Back End Teams | Display a map resource in the client component | 2-21-18
Directions Component | Front/Back End Teams | Display directions resource in the client component | 2-21-18
MVP Live views | Front/Back End Teams | Connect MVP assets to app Skeleton | 2-21-18
Soft Launch MVP | All Teams | Test Deployment Friends & Family Reviews | 2-28-18
Full Feature Deployment | All Teams | Deploy Full Feature App Out to the World! | 3-28-18
-- | -- | -- | --
