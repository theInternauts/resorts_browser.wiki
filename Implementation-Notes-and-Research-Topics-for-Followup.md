## **Angular thoughts**
- ~~I have no idea how to deploy Angular yet~~
- **need to unify Resorts and AOA** data types into single data service across the app so a new **Plotly Data service** can be created using the unified data service as a source.
- ~~can't use router when trying to make a SPA.~~ **FALSE**
- ~~lifecycle events are less useful in the absence of a router -- **it's possible that I abandoned the router too soon** and caused all of these lifecycle issues for myself.~~ **TRUE**
- ~~probably need to throttle event handlers in the absence of the desired single-fire lifecycle events~~ **MOSTLY FALSE**
- Two Words: Dependency Injection.  Need to do better about that.  The afore mentioned future data services can help with some of that.
- Should prolly convert Plotly charts into custom Directives so they can be exposed as a sub view with more intuitive data binding.
- need to rethink _entire_ HTML structure of app to be more HTML5 tag compliant for SEO (and the future of the web in general) -- not sure how much Angular will support this
- Not liking the global scoping of external scripts included via HTML script tags. The same goes for web fonts
- what are the best practices for registering JS classes from external libs with Typescript? *Not everything in the world is (or should be) a node module* that's installable via NPM.
- If external libs are registered (to solve scoping issues *and* allow for a build) what's process for staying updated?  NPM? What's preferred dependency manager for Angular?
- need to bundle and minify embedded assets into minimal requests
- need test suite
- ~~when should a _@input_ variable be a service instead? Is that to better handle change events system wide? Single source of truth?~~ **IF DATA NEEDS TO PERSIST ACROSS ROUTED VIEWS USE A SERVICE. IF A CHILD VIEW DEPENDS ON A PARENT VIEW'S DATA, PROLLY USE A @INPUT**
- would like to add either an state/event object inside the lifecycle event to say WHAT changed or a specific system for listening to specific _@input_ values for changes




## **Extras Added and Challenges Addressed:**
- Creates a view that charts all resort's Lifts, Trails, and Acres data
- Imports .xls, .xlsx files
- Imports .csv delimited files
- Imports tab delimited files
- Exports as .xlsx files
- magnify's image of resort trail for easier viewing



## **UX Concerns**
- charts need titles
- assumes data set is complete and properly formatted and character encoded ==> need checks and handlers for dirty data
- need better main menu label names AND icons
- W3C accesiblity standards and US Workforce Rehabilitation Act: Section 508 compliance hasn't been taken into account -- not sure how much Angular will support this
- Resort cards are optimized for seeing relavant info quickly
- **more could be done; but need more use case info:**
  - could add resort url to resort card (open in new tab)
  - could add link to Google maps directions to resort card (open in new tab)
  - fullscreen image modal may be better for resort course map image (utilize more space and keep zoom functionality)
  - need keyboard hotkeys
  - maybe utilize clipboard
