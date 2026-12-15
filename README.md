# Pugo

A cozy savings pet game. Every peso you save helps Pugo, a little quail, hatch, grow and build a flock.

**Live site:** [tinapaaay.github.io/Pugon---Savings-Tracker](https://tinapaaay.github.io/Pugon---Savings-Tracker/)

Pugo started as Pugon, a recipe-themed savings tracker. It was rebuilt as a pixel-art pet game so that saving feels like caring for something, not just filling a progress bar. It records amounts you type in; it does not move money or connect to a bank.

## Features

- An egg in the backyard nest hatches into Pugo the chick on your first saving
- Pugo wanders, pecks, naps and reacts when you tap it
- Earn 1 coin for every ₱10 saved, plus 10 starter coins when Pugo hatches
- A food shop with everyday food (seeds, worms, berries) and Filipino treats (pandesal, ensaymada, turon, lechon)
- Moods based on feeding: happy, hungry or sleepy
- Growth by total saved: chick, young quail (₱1,000), adult quail (₱5,000) and Golden Pugo (₱25,000)
- Savings goals with 25%, 50%, 75% and 100% milestones that unlock a salakot hat, new treats and a flower patch
- Finishing a goal lays an egg that hatches into a new flock member you can name (up to 3 for now)
- Sound effects with a mute button, and everything saves in your browser with `localStorage`
- Responsive layout that zooms in on phone screens

## Built With

- HTML5
- CSS3
- JavaScript with the Canvas API
- Pixel art made with Gemini

## What I Practiced

- Drawing and animating a game scene on a canvas
- Slicing sprite sheets in code
- Keeping game state in one object and saving it with `localStorage` and `JSON`
- Splitting code into files (`script.js`, `goals.js`, `flock.js`)
- HTML `dialog` elements and accessible buttons, labels and progress bars

## Author

Christine Joy Espiritu

- GitHub: [@tinapaaay](https://github.com/tinapaaay)

## Development guide

See [Development and maintenance](docs/DEVELOPMENT.md) for setup, source files, limits, editing instructions, verification and deployment.

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.
