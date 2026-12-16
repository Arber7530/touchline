# TOUCHLINE

A free, static sports dashboard and installable PWA.

## Deploy
In this repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. GitHub Pages will publish the site at:

https://Arber7530.github.io/touchline/

## Data and model limitations
Football fixtures and standings use ESPN public but undocumented site endpoints. These endpoints can change and competition coverage varies; unavailable competitions may show no results. The app does not fabricate unavailable results.
The experimental football forecast uses a simple Poisson goal model based on available standings. It is not trained or back-tested and is not betting advice. No bookmaker odds, injuries, lineups, or player-level statistics are integrated.
Forecast history is stored in this browser only. Live data requires an internet connection; the app shell is cached for offline reopening.


## Install as an app
- **iPhone:** Open the published site in Safari, tap Share, choose **Add to Home Screen**, then tap Add. Launch TOUCHLINE from the new Home Screen icon.
- **Android:** Open the site in Chrome and use **Install app** or **Add to Home screen** from the browser menu.

The site is a Progressive Web App (PWA), not a native App Store / Play Store application. It can launch in its own app-style window and cache its interface for offline reopening. Live sports data still requires an internet connection.

## Current feed coverage
The fixture feed requests each date separately (the ESPN scoreboard does not support a reliable multi-day range on all sports endpoints). It loads a rolling window covering the previous 7 days and next 14 days across the configured football competitions. Coverage still depends on ESPN publishing that competition's schedule. Basketball is not yet connected and is marked as coming soon in the interface.
