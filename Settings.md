# Settings

These are the options and their default values.

| Option | Default | What it does |
| --- | --- | --- |
| Units | mph | Shows speed in mph or km/h. |
| Speed alert limit | 80 | Speed that triggers the alert. |
| Keep screen on | on | Stops the screen from sleeping while the app is open. |
| Background tracking | on | Keeps recording with the screen off. |
| Offline mode | off | Uses only the saved speed limits and makes no network calls. |
| Dark mode | system | Follows the phone, or forces light or dark. |
| Orientation lock | unlocked | Lets the screen rotate, or locks it to portrait or landscape. |
| Accuracy threshold | 25 m | Drops GPS samples with a worse accuracy. |
| Minimum segment | 3 m | Shortest distance used for a speed sample. |
| Smoothing (EMA alpha) | 0.25 | Higher values follow the raw speed more closely. |
| History window | 600 samples | Number of samples kept for the speed graph. |
| Maximum plausible speed | 200 mph | Drops samples above this value. |
| Sample interval | 1000 ms | How often the app reads the GPS. |
| Minimum time delta | 0.3 s | Shortest gap between two samples. |
| Maximum time delta | 10 s | Longest gap before the app starts a new segment. |

**Reset to defaults** clears every option and puts the values above back.
