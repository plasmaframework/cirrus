# Cirrus

A weather app built with [Plasma](https://github.com/plasmaframework/plasma) in [Blood](https://blood-lang.org/). Compare forecasts across 20 cities, browse 20 years of Sydney weather and keep a journal in SQLite. The first forecast comes from a saved snapshot. Even the weather can be reproducible.

> **Early pre-alpha.** Plasma and Blood are experimental. [Blood documents gaps in ownership checking and unaudited cryptography and TLS](https://github.com/anomalyco/blood/blob/v0.0.19/.github/SECURITY.md). Keep the app on a trusted machine and use disposable data. Anyone who can reach the server can read and edit the journal.

![Sydney forecast and the harbour at sunset](https://raw.githubusercontent.com/plasmaframework/plasma/5a56abf6e988f7bd9c1f3255c87cf56e88ba3d7b/tutorial/screens/sydney.jpg)

## Run it

Install [Blood 0.0.19](https://github.com/anomalyco/blood/releases/tag/v0.0.19), Git and a native compiler and linker. On Apple silicon, the Xcode Command Line Tools supply the build tools. The first build fetches the pinned packages.

```sh
git clone https://github.com/plasmaframework/cirrus.git
cd cirrus
blood check
blood test
blood run cirrus.main
```

Open [Cirrus](http://127.0.0.1:8055/) or the [illustrated tutorial](http://127.0.0.1:8055/tutorial). You can also open `public/tutorial.html` offline. Stop the server with Ctrl+C.

If you have the [Plasma CLI](https://github.com/plasmaframework/plasma#get-started), use `plasma dev` to rebuild when Blood files change. Run `plasma build` and then `./bin/weather` for a standalone build. Start it from the project root with `public/`, `data/` and `shared/` in place.

## Follow the seven lessons

This repository is the finished application. Its [package manifest](cirrus/package.blood) imports the runtime, HTTP client and SQLite adapter directly from one revision of Plasma. The CLI generates the same application with local package sources so each lesson is self-contained.

To build it yourself, run `plasma new lessons --weather --lesson 1` in a fresh directory. Work through [the tutorial](https://github.com/plasmaframework/plasma/blob/main/tutorial/weather.md) and run `plasma lesson 2` inside `lessons` when you’re ready to move on.

- [Application](cirrus/main.blood) wires up the server, database and forecast provider.
- [Routes and actions](cirrus/controller.blood) serve the page, data and journal requests.
- [Forecasts](cirrus/forecast.blood) use the Plasma HTTP client with live and offline providers.
- [History](cirrus/archive.blood) and [journal entries](cirrus/notes.blood) use bound SQLite queries.

## Working with a coding agent

Open this repository and ask your agent to read [AGENTS.md](AGENTS.md). The included [routes and forms](.agents/skills/plasma-routes/SKILL.md) and [HTTP and SQLite](.agents/skills/plasma-data/SKILL.md) skills can help with a change to the app. Start the first test with saved forecasts and a temporary `WEATHER_DB`. Use [plasma-start](.agents/skills/plasma-start/SKILL.md) to set up the CLI or start a separate project.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `HOST` | `127.0.0.1` | Listen on a local IPv4 address. |
| `PORT` | `8055` | Change the port if another app is already the BOSS. |
| `WEATHER_DB` | `weather.sqlite` | Select a private SQLite file outside the public directory. Use one file per server. |
| `WEATHER_OFFLINE` | Saved data | Only `0` opts in to live Open-Meteo requests. Check the [usage terms](https://open-meteo.com/en/terms) first. |

## Licence and credits

The application code and documentation are [MIT licensed](LICENSE). Weather data by [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [data credits](data/README.md) and [notices](NOTICES.md) for dependencies and artwork.
