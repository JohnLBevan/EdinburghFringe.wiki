#Data Model

Venue
- Name
- Address
- Coords (i.e. so we can put on map)
- Facilities (e.g. bar, air conditioning, wifi, disabled access)

Performer
- Name
- Sites (e.g. links to their official website, YouTube, Twitter, FB, etc)
- Performers (e.g. if a collaborative effort, links to the component members of that collab)
- Description / Bio

Performance
- Name
- Performer
- Site
- Description
- Tags (comedy, drama, art, etc)

Event
- Performance
- Venue (could be held at performance venue; depends if events move around)
- Ticket Venue (i.e. where can tickets be purchased/collected from; again may be performance or may move around)
- Date
- Start Time
- End Time
- Ticket Price

Feedback / ratings / comments / community info
Who's attending or previously attended / for organising with friends & getting their feedback
(Privacy considerations/settings) on the above community content)

#OData / Web Services / Rest / API
- List of each of the data model items / with filters
- Inclulde API for uploading new data
- Use OAuth to allow our app & others to interact with the api; probably not important for reading (though may be useful to know who's using so we can contact to inform of changes / limit access if consuming too much bandwidth / etc); however definitely required if uploading data as we'll want to avoid rubbish
- http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api
- http://www.odata.org/blog/how-to-use-web-api-odata-to-build-an-odata-v4-service-without-entity-framework/

#App
- Download performance/event info to make available offline / have settings to allow auto sync (e.g. wifi only / whenever / etc).
- Have the venue area available offline in maps so navigation can be done without data connection (http://stackoverflow.com/questions/16525822/offline-mode-for-android-app-using-google-maps-api)
- Search - include free text or by field, allow for misspellings & partial words, list results by relevance, filters by event's date range, price, performer, venue, favourited items, etc.
- (requires data) show what's sold out / what's close to selling out 
- Purchase tickets through the app (may not be possible; depends on whether ed fringe provide an api / allow this)

#Where does data come from
- Some data could be copied out of the guide (given permission)
- Some could be input by performers (should be more effective than flyering, so if they're aware of the app may be simplest).  Input would likely be through the site rather than the regular app (or maybe create a separate app as performers may only have access to phones rather than computers?).
- Need way to verify those uploading data (or moderate after) to ensure genuine info / no one tries to spoof competition / no "trolling" fake events.


#nice to haves
- though payments for fringe may be hard to sort out, charity fundraisers could be done using something like the virgin money api (they were also the 2016 sponsors, which is a nice coincidence): https://developer.virginmoneygiving.com/

