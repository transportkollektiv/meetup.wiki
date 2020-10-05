# Digitransit edition 
This meetup today will be held in english, as the finnish developers of digitransit are attending the meeting in order to tell us about the new User Interface for digitransit and to talk how to further develop digitransit together. 

## digitransit-ui next
* https://next-dev.digitransit.fi/?locale=en
* joel, developer on the digitransit project
* Mobile App is not OS, but probably one day will be...
* New UI
  * search/entrypoint now as sidebar, to have the same interface as the [new hsl website](https://uusi.hsl.fi)
  * departure date/time picker now a prominent element
  * Favorites moved to left side bar
  * HSL has user-data-integration, if logged in, stuff like favorites is using this - but local storage is still supported 
  * Many people did not use former Near you view, now they are less prominent, Now it is grouped by bus, click shows in the map how to get there 
  * Favorite stops may be defined and will show up on the list as well
  * Citybikes also listed in Stops near you
  * Search for Stops/Routes no longer in the same search box, has its own now
  * Search History now included in the origin/destination search boxes - remembers ~3 last searches
  * Disruption Info Popup got removed, is now handled by extra service (no longer part of digitransit)
  * GoLive will be next month
  * You might find some errors, please provide feedback, is not yet adapted for other configurations
  * Lots of Settings/Options have been simplified. Might change, as feedback asks for former options
  * Weather! Using open api of finnish weather forecast authority 
  * Street mode selectors have been removed in favor of alternative queries displayed as summary buttons above query results
  * Park & Ride and Take your bike to train as combined "Route with bike"-Summary
  * Trip summary visualizes relative length of trip legs
  * Print-function is currently gone, coming back in the future
  * Locations of the Vehicles are already visible on the route overview
  * Earlier/Now/Later buttons might be replaced by infinite scroll, but currently a11y issues
  * Route View basically the same, only new style
  * Bus stops icons might receive a direction indicator
  * Selected stops near the current users location display walking path suggestion
  * Stop marker now open directly the stop view
  * Map layer options are gone. May come back in a more simplified version
  * "I'm travelling by" mode selector is gone, somewhat moved into the settings as "my own transportation modes"
  * url parameters for the settings are gone, caused problems
  * header is different for hsl and other instances
* Future
  * real time navigation on mobile, showing steps while travelling (maybe only in the app)
  * showing next departure times for parts of the route, if you miss a bus
* Removed
  * scooter support
  * elevation display 
  * longer distance cycling (>15km), maybe settings for this coming back
* dev
  * hsl website and digitransit share components (like header bar) via npm packages
  * maybe switching to mapbox gl and vector tiles from leaflet

## Q&A:
* zone limits: geocoder returns also Zone for the chosen location. zones showed in the map are handled by the ui, not by the router
* some instances using digitransit more as an open data view - some in finland are doing this too, so the requirement is seen
* alternative queries may increase server load, but removing the list from the start page should decrease it again. also, with the move to OTP2 it should be more efficent
* OTP2 coming more like next year, (someone) implemented the old digitransit-graphql-api in otp2 - move to new graphql-api is happening. 
* what happens with pull requests to otp1?  
new review and release process for otp1 might come, because some more people want still releases. but hsl/digitransits focus is fully on otp2
* Most of digitransit is developed by a team (about 10 people, but lots of part-time) at HSL. Oulu is having an own fork and dev team. Most contributions were translations or bugfixes. Some are coming from ex-developers of digitransit.
* Funding is coming from hsl, the organization of lots of public transport companies (walti?) and trafikom(?) on the national level.
* Other instances, like estonia and italy are also forks - contact happens with slack channels, like the #topic-digitransit_international in the HSL slack
* DT Product Owner at HSL: Milla Laita
* HSL has one person full-time for improving osm data, monitoring and QA.


## Announcements / Werbeblock
* energyhack.de, this weekend
* Einfach Einsteigen Hackathon Nahverkehr für Bremen/Niedersachsen: https://einsteigen.jetzt/hackathon 2-4.10  
Aktuell 10 Angemeldete. Wir freuen uns über Werbung/Tipps, wie wir potentielle Zielgruppe noch besser erreichen können.   
Unterstützung von VBN (Verbund), ZVBN (Aufgabenträger) und BSAG (lokales Nahverkehrsunternehmen) ist da.
* Jemand Interesse, gute Beispiele für OpenData, Intermodalität, etc. beim VCD, Arbeitskreis ÖPNV in einem Workshop vorzustellen?  
→ call Wolfgang -- wolfgang.sprick@vcd-hessen.de sucht Vorträge zu intermodal, Open Data, Open Source rund um das Thema ÖPNV für Online-Format, "schnelles Format" (maximal 60 Minuten)
* OpenData-Lösungsaktionen für Konferenz der Verkehrs-Vorsitz, gerne an Mark geben → wege@einsteigen.jetzt



