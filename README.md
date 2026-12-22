# Home Weather Map

A single-page, no-install weather map for home use. Forecast for the area around your location: temperature, chance of rain, rain amount, cloud, wind, gusts, feels-like, humidity, plus radar and satellite overlays.

## Use
- **Products** (top buttons): Temperature, Chance of rain, Rain amount, Cloud cover, Wind, Gusts, Feels like, Humidity, Satellite only.
- **Time**: Now, then a button per day (7 days). Slider, -1h/+1h, and Play to animate the day.
- **Numbers**: values written on the map (temperature, % rain, wind speed beside arrows). Colour legend with tick numbers is under the map.
- **Auto rng**: colours stretch over the day's min/max so small differences show. Off = fixed absolute scale. **Bands** gives stepped colours.
- **Zoom**: the "20/40/60/100 km" button (half-width of the map).
- **Tap the map** to read every value at that point; "back to my location" returns.
- **GPS** uses your device location once. **Place** accepts a town name (e.g. Dubbo) or `lat, lon`. The location is remembered.
- The table lists each day's min-max, peak rain chance, rain total and peak wind; tap a day to jump to it.
- **Radar** and **Satellite** are observed images and only show for the current hour.

## Put it on GitHub Pages (new repo)
1. github.com > New repository, e.g. `home-weather`, Public, Create.
2. Add file > Upload files, drop `index.html` and `README.md`, Commit.
3. Settings > Pages > Deploy from a branch > `main` / root > Save. After a minute it is at `https://YOURNAME.github.io/home-weather/`.

## Notes
Data: Open-Meteo.com (CC BY 4.0), model resolution about 10-25 km. Radar: RainViewer. Satellite: JMA Himawari-9. Base map: Natural Earth (public domain). Reference only.
