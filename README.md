# Police Escape: a flight game across Europe ✈️👮

**▶ Play it: https://nikadeg.github.io/flight-game/**

You're a thief escaping from Helsinki. You make five flights across Europe, and each round you have fewer destinations to pick from. The police always wait at the airport nearest to where you just were. Choose a destination they won't expect, or get caught.

A team project from the Software Engineering programme at Metropolia University of Applied Sciences.

## How it works
- **Frontend:** HTML, CSS and vanilla JavaScript, with a [Leaflet](https://leafletjs.com/) map on OpenStreetMap tiles.
- **Game data:** one main airport per European country, taken from the public-domain [OurAirports](https://ourairports.com/data/) dataset (`airports.json`).
- **Police logic:** a great-circle (haversine) distance check that picks the option nearest to your previous airport.

The original course version ran on a **Python / Flask + MySQL** backend. That code is still here, in `flight_game.py`. For the live demo, the data and the distance check moved into the browser, so the game runs as a static site on GitHub Pages.

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Team
@maria-mazaeva · @NikaDeg · @hjrikardsen · @andreluhtajarvi

**My part (NikaDeg):** the game loop and round logic, the Leaflet map view, the "nearest airport" police logic (the Flask POST endpoint, later moved into the browser), and the serverless version for GitHub Pages.

Mirrored from [maria-mazaeva/flight_game-group-3](https://github.com/maria-mazaeva/flight_game-group-3). The full commit history is kept.
