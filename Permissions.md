# Permissions

The app asks for these permissions:

| Permission | Why |
| --- | --- |
| `ACCESS_FINE_LOCATION` | Reads your speed and position from GPS. |
| `ACCESS_COARSE_LOCATION` | Gives an approximate position when precise location is not granted. |
| `FOREGROUND_SERVICE` | Keeps trip tracking alive while the app is in the background. |
| `FOREGROUND_SERVICE_LOCATION` | Declares that the foreground service uses location. |
| `POST_NOTIFICATIONS` | Shows the tracking notification on Android 13 and later. |
| `INTERNET` | Fetches speed limits and map tiles. |
| `ACCESS_NETWORK_STATE` | Checks whether the phone is online before a lookup. |

## Privacy

- Trips, the speed limit cache and the diagnostics log stay on the phone.
- The app sends your position only to OpenStreetMap and its Overpass mirrors, to ask for the road data around you. It sends no account, no identifier and no trip history.
- Offline mode stops those calls.
