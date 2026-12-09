---
title: Ride-Dash for iPhone privacy policy
---

# Ride-Dash for iPhone — Privacy Policy

_Last updated: 5 December 2026 (first iPhone version)_

Ride-Dash is a car dashboard for your iPhone. It has no user accounts, no analytics, no advertising and no server of its
own. It does not track you.

## Location

Ride-Dash uses your iPhone's location **while you use the app** ("While Using the App") to show speed, heading, the map,
trip distance and the trip log. If you turn on *Track trip in background* (Settings › Location), location updates
continue while another app is on screen, and iOS shows its blue location indicator. Ride-Dash does not ask for "Always"
access.

- **Trip log:** finished trips (times, distances, speeds, start and end coordinates and a GPS track) are stored **only on
  your iPhone**, in the app's private storage. They leave the iPhone only if you export them yourself (Settings › Trip
  & speed › Export trips to Excel) and choose where to save or share the file. "Delete all trip data" removes them
  permanently; deleting the app also removes them.
- **Weather (optional, on by default):** to show the outside temperature, an approximate position (rounded to about
  1 km) is sent to [Open-Meteo](https://open-meteo.com/) at most every 20 minutes. You can turn this off in
  Settings › Display.
- **Speed breakers and cameras (optional, on by default):** to warn before speed breakers and cameras, the app downloads
  those mapped in [OpenStreetMap](https://www.openstreetmap.org/) for about 5 km around you from the
  [Overpass API](https://overpass-api.de/), sending an approximate position (rounded to about 1 km). This happens only
  when you reach an area not downloaded in the last 30 days; the results are kept on your iPhone. You can turn this off
  in Settings › Trip & speed.
- **Speed limits (optional, on by default):** the speed limits mapped in OpenStreetMap for about 5 km around you are
  downloaded the same way (approximate position, rounded to about 1 km; only for areas not downloaded in the last 30
  days; kept on your iPhone). Turn off Settings › Trip & speed › Road speed limits to stop it.
- **Map and street names:** the map downloads map images and data for the area on screen from
  [MapTiler](https://www.maptiler.com/) (Classic map style) or [OpenFreeMap](https://openfreemap.org/) (Modern map
  style), both made from OpenStreetMap data. The name of the road you are on is read from MapTiler's map data for the
  area around you and kept on your iPhone for 30 days. As with any map, the requested area reveals the approximate
  region being viewed. Ride-Dash adds no identifiers.
- **Parking spot:** when a trip ends, its last good position is saved as your parking spot ("Where's my car"). The last
  10 spots stay **only on your iPhone**; sharing one is up to you.
- **Navigation:** when you long-press a place on the map or pick a search result and confirm **Navigate**, your current
  position and the destination are sent to [GraphHopper](https://www.graphhopper.com/) to calculate the route shown on
  Ride-Dash's map; while you drive, a new route is requested the same way when you leave the old one. With the second
  button instead, the destination is handed to Google Maps if it is installed, otherwise to Apple Maps. Nothing is sent
  unless you confirm.
- **Place search:** the text you type in the map's search box and your current position (to list nearby places first)
  are sent to GraphHopper when you search. Ride-Dash keeps neither the searches nor the routes.
- **Your own GraphHopper key (optional):** a key you enter in Settings › Map › Navigation is kept in the iPhone's
  Keychain, on this device only (not in backups), and sent only to GraphHopper with your routes and searches.

## Motion & Fitness (barometer)

During a trip, Ride-Dash reads the iPhone's barometer to tell uphill, downhill and ghat roads. The readings are used on
the iPhone only; they are not stored or sent. iOS asks for this once, on the dashboard. If you don't allow it, GPS
altitude is used instead. You can change it in the iPhone's Settings › Privacy & Security › Motion & Fitness.

## Microphone and speech recognition (voice reports)

Only when you tap the **microphone** button on the dashboard, Ride-Dash listens once for a road report ("camera",
"traffic", "pothole"…) using Apple's speech recognition. It runs on the iPhone where the iPhone supports that; otherwise
the one phrase you say is sent to Apple to be recognised, under [Apple's privacy policy](https://www.apple.com/legal/privacy/).
Ride-Dash keeps only the report type it recognised; it does not record or store audio and never listens in the
background or for a wake word. iOS asks for both permissions the first time you tap the button; you can change them in
the iPhone's Settings › Ride-Dash.

## Road reports and voice alerts

- Speed breakers, cameras, congestion, potholes and other hazards you report with the **Report** button or by voice are
  stored **only on your iPhone** (and in backups you make). They are not shared with anyone.
- Voice alerts are spoken by your iPhone's own voices; Ride-Dash sends nothing for them.

## Other data

- Settings and pictures you add (logo, background) are stored only on your iPhone.
- No personal information (name, email, contacts, photos) is collected.
- **Backups:** the app's data on your iPhone (trips, settings, reports) is part of your iPhone's iCloud or computer
  backup, as your iPhone's settings decide. *Back up trip data* (Settings › Trip & speed) writes a file with your trips
  and, if you choose, your settings, reports, saved routes and places; Ride-Dash creates it only when you ask and saves
  it only where you choose (or hands it to the app you pick to share it). Your GraphHopper key and your pictures are not
  included.
- **Feedback:** *Send feedback* in Settings › About opens your mail app with Ride-Dash's version, your iPhone model and
  iOS version filled in; nothing is sent unless you send the email.
- **App updates** come through the App Store, under Apple's terms.

## What the App Store shows

Ride-Dash does not track you. Its App Store privacy details list only **location, not linked to you**: the positions
sent to the services above for the map, weather, road data, routes and searches.

## Children

Ride-Dash is not directed at children.

## Changes and contact

Changes to this policy will be published with app updates and on this page. Questions:
[ridedash.app@gmail.com](mailto:ridedash.app@gmail.com)

[Back to the home page](index.html)
