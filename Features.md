# Features

- **Speedometer:** shows your current speed from GPS. It smooths the reading and drops samples that are too inaccurate or not plausible.
- **Speed limit:** looks up the limit for the road under you and shows it next to your speed. See [Speed limit data](Speed-Limit-Data).
- **Speed alert:** turns the speed red when you pass the limit of the road, or the alert limit you set in [Settings](Settings). It is a visual warning only: the app plays no sound.
- **Speed chart:** draws the recent speed history under the speed.
- **HUD mode:** flips the display so it reads correctly when the phone lies on the dashboard.
- **Map:** shows your position on OpenStreetMap tiles. When **Road Speed Limits** is on, it also colours the nearby roads by their limit and puts a speed badge on each road: green up to 25 mph, blue to 45, orange to 65, red above. Road limits need a zoom of 11.5 or closer.
- **Trips:** records a trip while you drive, then lists it with its stats. See [Trips](Trips).
- **Background tracking:** a foreground service keeps the trip running when the screen is off.
- **Diagnostics:** keeps a log of speed limit lookups that you can export as CSV. See [Diagnostics](Diagnostics).
