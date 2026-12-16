# TOUCHLINE

A free, static sports dashboard and installable PWA.

## Deploy
In this repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. GitHub Pages will publish the site at:

https://Arber7530.github.io/touchline/

## Data and model limitations
Football fixtures and standings use ESPN public but undocumented site endpoints. These endpoints can change and competition coverage varies; unavailable competitions may show no results. The app does not fabricate unavailable results.
The experimental football forecast uses a simple Poisson goal model based on available standings. It is not trained or back-tested and is not betting advice. No bookmaker odds, injuries, lineups, or player-level statistics are integrated.
Forecast history is stored in this browser only. Live data requires an internet connection; the app shell is cached for offline reopening.
