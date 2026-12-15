# Development and maintenance

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.

## Implementation and boundaries

`script.js` holds the game: the canvas scene, Pugo's movement and moods, coins, the food shop and saving. All progress is one object saved under `pugo-save-v1` in localStorage. `goals.js` handles savings goals, milestones and rewards, and `flock.js` handles the eggs and flock quail (`FLOCK_LIMIT` is 3). Both load before `script.js`. Art lives in `assets/`; sprite sheets use a magenta background that is removed in code. If `assets/food.png` is missing, the shop uses small placeholder icons drawn in code. Display currency is PHP. This records manually entered amounts; it does not move money or connect to a bank. Saves from the older Pugon tracker (`pugon-goals`) are not carried over.

## Make changes

Edit growth stages in `FORMS`, coin rates in `PESOS_PER_COIN` and `STARTER_COINS`, and shop items in `FOODS` (all in `script.js`). Edit milestone rewards in `MILESTONE_REWARDS` (`goals.js`) and flock size and colors in `flock.js`. Edit dialogs in `index.html` and appearance in `styles.css`. To test moods, add `?days=N` to the address to pretend N days passed since Pugo was fed.

## Source map

- [`index.html`](../index.html)
- [`script.js`](../script.js)
- [`goals.js`](../goals.js)
- [`flock.js`](../flock.js)
- [`styles.css`](../styles.css)
- [`assets/`](../assets)

## Verification

No automated test command is provided by this repository. The following manual checks are a checklist, not a claim that browser QA has been completed.

1. Add a first saving and confirm the egg hatches, coins appear and the total updates after a refresh.
2. Buy food in the shop and confirm Pugo eats it; try `?days=2` and `?days=4` for the hungry and sleepy moods.
3. Create a goal, add savings to it, and check the 25/50/75/100% rewards; at 100% hatch and name the flock egg.
4. On a disposable origin, test Start over and the mute button.
5. Inspect the browser console and Network panel for missing assets or script errors; check keyboard access, phone width, and 200% zoom.

## Deployment

The live site is GitHub Pages at https://tinapaaay.github.io/Pugon---Savings-Tracker/. Serve the tracked HTML, CSS, JavaScript, and required assets from a static host, preserving relative paths and filename case. There is no application server or environment-variable configuration in this checkout. Verify the actual deployment URL, external resources, and the checks below after publishing. A repository existing on GitHub does not by itself prove Pages is enabled.

## Keep documentation current

Update the README and this guide when entry points, dependencies, behavior, or deployment steps change. Record commands actually run and distinguish them from pending manual checks.
