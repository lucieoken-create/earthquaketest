# The big tickle

A countdown with an earthquake warning.

**[Open the countdown](https://lucieoken-create.github.io/earthquaketest/)** · Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![Something big is coming to Switzerland, in glowing lava letters above a countdown clock](docs/readme/countdown.jpg)

*Pictured on April 1, 2026, with 12 days to go.*

## The idea

Something big was coming to Switzerland on April 14, 2026, and it deserved a seismic alert. The page counts down to midnight Zurich time in lava-colored type while the ground gets restless: the screen shakes, embers drift up and a seismograph runs across the page.

The date has passed, so the live page now announces that the big tickle has arrived.

## How it's made

This was a first project with Claude Code, in March 2026, starting from a light design in Figma. It's one HTML file with no build step, set in Anton and Space Grotesk.

**One interesting thing:** the shakes are scheduled at random intervals. You can't learn the rhythm, so each one catches you out a little.

## Run it

Open `index.html` in a browser.

## Reuse it

In the script near the bottom of `index.html`, `TARGET` sets the date and time. The arrival message is in `updateCountdown`. Every push to `main` publishes to GitHub Pages.
