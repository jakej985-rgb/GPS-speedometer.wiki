# Trips

A trip starts when you start tracking and ends when you stop it. The app saves the trip and its points in a local database, so a trip survives an app restart.

## Trip history

The **Trip History** screen lists each trip with its name, its date and time, its distance and its maximum speed. Tap a trip to open it.

## Trip detail

The detail screen shows the distance, the maximum and average speed, and the duration. From there you can:

- open the route on the map;
- export the trip as GPX, as a summary CSV or as a points CSV;
- export the speed limit diagnostic log;
- delete the trip.

The trip detail does not list the speed limit lookups of that trip. The log is one list for the whole app. See [Diagnostics](Diagnostics).

Trips are stored on the phone only. Nothing is uploaded.

Background tracking is a setting. When it is on, a foreground service keeps recording while the screen is off, and a notification shows that tracking is active.
