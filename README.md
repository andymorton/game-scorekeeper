# <img src="public/icon.svg" width="40" alt=""> Score keeper

A web app for scoring games played in rounds, such as Flip 7 or Llama. Add players by full name, enter each round's points, and it keeps the running totals.

![The score keeper on a phone: setting up, a Flip 7 game and a Llama game](docs/screenshot.png)

- Sorts by total points after every round; switch to name order at any time.
- Shows each round's points and running total. Tap a round number to correct or delete it.
- Presets for Flip 7 (to 200, highest wins) and Llama (to 40, lowest wins, minus scores on), or set your own rules.
- Optional target score with winner and tie detection. Highest or lowest total can win.
- Optional minus scores. Rename, add or remove players mid-game.
- Works offline and can be added to a phone's home screen.

Scores are saved in the browser on the device that enters them. They are not shared between devices.

## Run locally

```sh
npx serve public
```

There is no build step. The whole app is `public/index.html`.

## Deploy to Azure

1. In the Azure portal, create a Static Web App on the Free plan. Choose **Other** as the deployment source, then copy its deployment token.
2. In this GitHub repository, add an Actions secret named `AZURE_STATIC_WEB_APPS_API_TOKEN` with that token.
3. Push to `main`. The workflow in `.github/workflows` publishes the `public` folder.
