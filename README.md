# final project

Using traffic cameras to count buses in the new Atlantic Ave bus lane; also, analyzing real-time bus speeds and comparing to historical speed data. 

## Counting Buses with a Traffic Camera (flatbush_atlantic_cam_analysis.ipynb - start here)

This notebook downloads 2 hours of real-time images from the NYC DOT traffic camera at Flatbush/Atlantic (right outside Barclays Center). It then counts buses passing through the bus lane using Ultralytics' YOLO model and OCSortTracker. 

The mode (with conf = 0.2) found that 156 buses passed through the bus lane in a two-hour period during rush hour on a Thursday. I checked it by hand-counting a 15-minute period: the model found 23 buses and I found 22. That's pretty good!

## Realtime Bus Speeds (realtime_speed_analysis.ipynb)

I couldn't get Ultralytics' speed tracker to work, so I used realtime bus position data from the MTA's BusTime API to do a rough speed calculation. Looking at buses within the Flatbush Ave bus lane (identified by their next stop id), an hour of location data scraped during Wednesday rush hour gave me an average speed of 6.2 mph after data cleaning. 

I'm not 100% confident in my speed calculation, but it seems to follow the MTA's description of how their speed is calculated (to include "everything a bus will encounter on its route, including the time the bus dwells at stops to pick up passengers", etc). See their description [here](https://data.ny.gov/api/views/kufs-yh3x/files/40a05f94-c74b-464c-a5f9-96205ac2c6f8?download=true&filename=MTA_BusRouteSegmentSpeeds_Overview.pdf). 

note: this notebook needs an API key from the MTA: fill out [this form](https://register.developer.obanyc.com) to request one

## Historic Bus Speeds (historical_speed_analysis.ipynb)

The MTA publishes average speeds between stops each month (most recent data is from November, before the bus lane was finished). I pulled average speed data for the B41 (which runs down Flatbush where the bus lane is ) from the API for Wednesdays between 4-6pm, the same time that I ran the realtime speed scraper for. In 2026, the B41 averaged 5.5 mph on that stretch of Flatbush. 

So if we compare to our speed calculation, we find a roughly 13% increase in speed after the bus lane was installed on Flatbush. Before publishing this, though, I'd want to speak to someone at the MTA about how they track speed (to make sure my algorithm isn't missing something obvious). 

Also, we could just wait until the MTA updates their historical speed data to include December 2026 (after bus lane installation) and then compare that to before installation; that would head off any possible complaints about our speed tracking methodology. 

note: this section needs a app token for NYC open data; get one by [creating an account](https://data.cityofnewyork.us/signup) and going to Developer Settings. 
