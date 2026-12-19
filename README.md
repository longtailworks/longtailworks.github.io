# Long Tail Works

The website of Long Tail Works, a small studio that makes useful tools and keeps them available. Served by GitHub Pages at https://longtailworks.github.io.

## Layout

- There is no home page: each product has its own page in its own folder. `index.html` only forwards visitors to `counterplot/` for now.
- `counterplot/index.html` is the CounterPlot product page; `counterplot/CounterPlot.html` is the released app (v10). Its source and history live in the separate Counterplot repository; each release is copied here.

- `compass/` is a small phone compass web app (https://longtailworks.github.io/compass/). Open it in Chrome on Android and use "Add to home screen" to install it as an icon. It reads the phone's magnetic sensor through the browser and shows true north, using the location and the World Magnetic Model (WMM2025, in `wmm.js`, valid to 2030); a tap on the chip switches to magnetic north.

Each future product gets its own folder beside `counterplot/`.
