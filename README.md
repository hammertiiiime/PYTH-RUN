# PYTH RUN

A playable, Pyth Network–inspired arcade runner built entirely in a single HTML file.

Pick a runner name, dash across a live-style market terminal, dodge volatility spikes and rogue sharks, and stack up `$PYTH` and `DATA` while the backdrop cycles through GOLD, BTC/USD, and PYTH/USD price charts.

![gameplay screenshot placeholder](./screenshot.png)

> Replace `screenshot.png` above with an actual capture of the game once you have one — it isn't included in this repo yet.

---

## Features

- **Custom runner identity** — enter a nickname on the start screen; it's saved locally and reused on your next visit, with a one-tap "change name" option
- **$PYTH and DATA collectibles** — grab coins and data-feed nodes as you run to build your score
- **Dynamic market backdrop** — a live-style candlestick chart renders behind the runway and rotates between GOLD, BTC/USD, and PYTH/USD every 15 seconds
- **Jumpable hazards, including sharks** — volatility spikes, grounded sharks, and flying sharks are placed with safe, jump-able spacing; flying sharks hover in the air, so staying grounded is sometimes the safer move. Sharks bare their teeth and open their jaws as the runner gets close.
- **Pyth-branded runner** — the player character is a purple badge carrying the Pyth Network mark, styled like an in-game power-up
- **Hearts / lives system** — three hearts, brief invincibility after a hit, and rare glossy health pills that restore a heart on pickup
- **Local leaderboard** — top 10 runs by score, saved to `localStorage` on this device, viewable from the start screen or the run-complete screen
- **Endurance run** — each run lasts up to 10,000 seconds, with a difficulty ramp that speeds things up the longer you survive
- **Run summary screen** — final $PYTH collected, data points, score, and time, with one-tap "run again" or "change name"
- **Responsive desktop/mobile gameplay** — keyboard controls on desktop, tap-to-jump on mobile/touch
- **Zero dependencies at runtime** — no build step, no bundler, no backend; everything runs client-side in one HTML file

## Controls

```
SPACE / ARROW UP   — Jump
TAP / CLICK         — Jump (touch & mobile)
ENTER               — Confirm runner name / start run
```

## Run locally

No installation or build step required.

1. Clone or download this repository
2. Open `index.html` directly in your browser

That's it — the entire game (markup, styling, and logic) lives inside `index.html`.

## Deploy with GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**
4. Select your default branch (e.g. `main`) and the `/ (root)` folder
5. Save — GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/`

The published URL opens directly into the game — `index.html` is the repository's entry point, and everything the game needs (HTML, CSS, JS, and Google Fonts loaded over HTTPS) works with static hosting. No server code, no environment variables, no build pipeline.

## Project structure

```
pyth-run/
├── index.html   # the entire game — markup, styles, and game logic
├── README.md    # this file
└── LICENSE      # MIT license
```

## Credits

- Built as a fan-made, Pyth Network–inspired arcade experience
- Price feed branding and terminology reference [Pyth Network](https://pyth.network) — this project is not an official Pyth Network product
- Fonts: [Orbitron](https://fonts.google.com/specimen/Orbitron) and [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) via Google Fonts

## License

Released under the [MIT License](./LICENSE).
