# Settings

The app groups the options in four cards.

## Display & Units

| Option | Default | What it does |
| --- | --- | --- |
| Use MPH (Imperial) | on | Shows speed in mph and distance in miles, or km/h and kilometres. |
| Keep Screen Awake | on | Stops the screen from sleeping while the speedometer or the map is open. |
| Speed Alert Limit | 80 | Turns the speed red above this value. Range 10 to 200. |
| Theme / Dark Mode | System | Follows the phone, or forces Light or Dark. |
| Screen Orientation | Auto-rotate | Auto-rotate, Landscape or Portrait. |

## Tracking & Updates

| Option | Default | What it does |
| --- | --- | --- |
| Background Tracking | on | Records trips while the app is minimised or the screen is locked. |
| GPS Update Frequency | 1000 ms | Time between GPS polls. Range 500 ms to 5000 ms. |
| Offline Mode (Zero Network) | off | Blocks every outgoing request and uses only local data and cached map tiles. |

## Tuning Presets

**Balanced**, **High Precision** and **Battery Saver** set the advanced values below in one tap.

## Advanced GPS Tuning

| Option | Default | What it does |
| --- | --- | --- |
| Accuracy Threshold | 25 m | Drops GPS samples with a worse estimated accuracy. Range 5 to 100 m. |
| Min Segment Distance | 3 m | Shortest move that adds distance to the trip. Range 1 to 50 m. |
| EMA Smoothing Factor (Alpha) | 0.25 | Higher follows the raw speed more closely; lower gives a smoother needle. Range 0.05 to 1.0. |
| History Window Size | 600 samples | Samples kept in memory for the statistics. Range 60 to 3600. |
| Min Delta Time | 0.3 s | Shortest gap between two updates. Range 0.1 to 2 s. |
| Max Delta Time | 10 s | Longest gap before the app resets the instantaneous speed. Range 2 to 20 s. |
| Max Plausible Speed | 200 mph | Drops speed spikes above this value. Range 50 to 350 mph. |

**Reset to Defaults** asks for confirmation, then puts every value above back.
