# Speed limit data

The app reads speed limits from OpenStreetMap. It asks for the map data around your position and takes the `maxspeed` tag of the road you are on.

## Lookup order

1. **OpenStreetMap map API** (`api.openstreetmap.org/api/0.6/map`) for the small box around you.
2. **Overpass API** mirrors, if the first call gives no limit. The app tries `overpass-api.de`, then `overpass.kumi.systems`, then `overpass.private.coffee`.

Each call sends a User-Agent that names the app and the project page, as the OpenStreetMap rules require.

## Cache

- Recent lookups are kept in memory, keyed by a grid of about 100 m.
- Road segments and their limits are saved in a local database, so a road you already passed needs no new call.
- **Offline mode** uses only the saved data and makes no network calls.

## When no limit is found

The app shows no limit for that road. It does not guess. The lookup is still written to the [Diagnostics](Diagnostics) log with its status, so you can see why.
