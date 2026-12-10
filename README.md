# Brawl Stars Archipelago: iPhone / Android web app

This is the original Brawl Stars Archipelago browser app. It connects directly to your Archipelago room as your slot. Choose a brawler and mode, record a win or loss, add optional match stats, and submit checks to the room.

It includes:
- Direct Archipelago WebSocket connection and automatic reconnect.
- Brawler and game-mode selection based on the connected seed's slot data.
- Win and loss submissions, Star Player tracking, and optional kills, damage, and goals.
- Brawler, mode, total-win, and stat milestones.
- Progress, received-item feed, and trap notifications.
- Shared win/stat counters and Trophy Tax state stored in the Archipelago room.
- Mobile-first layout for iPhone, Android, and desktop browsers.

## Host it with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow deploys the site after pushes to `main`.
4. When deployment finishes, open: https://thatoneguy2369.github.io/Brawl-AP/

In Safari, tap **Share → Add to Home Screen** to launch it like an app.

## Using it

- Room address: e.g. `archipelago.gg:38281` (use the port shown on the room page).
- Slot name: enter the exact `name:` from your generated YAML.
- Password: enter one only if the room requires it.
- The app remembers your room and slot and reconnects when you reopen it.
- Tap your name at the top twice to switch slots.

## Limits

- Rooms hosted on archipelago.gg work when their WebSocket endpoint is reachable from the browser.
- A self-hosted room on your PC usually will not work from the HTTPS site unless it offers secure WebSockets (`wss`).
- iOS may pause web pages in the background. The app reconnects when you return; items received while it is closed appear on reconnect.

## Updating

The checked-in `index.html` is the built app. `app.template.html` is its source template. The template expects the generated game data object from the Brawl Stars APWorld's `data.py`; update the embedded data when the APWorld's brawler or mode data changes.
