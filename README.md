# Brawl Stars Archipelago: iPhone / Android web app

A web page that connects straight to the Archipelago room as your slot. Pick a brawler and a mode, tap
**Submit Win**, and the checks go out. You don't need Discord or a PC running. In Safari, tap
Share → **Add to Home Screen** and it opens full-screen like an app.

It shares win counts and Trophy Tax with the Discord bot (both are stored in the room itself), so players
can use either one, even mixing them on the same slot.

## Host it (once, free, about 3 minutes) with GitHub Pages
1. On github.com click **New repository**. Name it `brawl-ap`, make it Public, and create it.
2. Click **uploading an existing file** and drag in everything from the `site` folder
   (`index.html`, `icon.png`, `manifest.webmanifest`). Commit.
3. Go to **Settings → Pages**. Under Source pick **Deploy from a branch**, choose `main` / root, and save.
4. After a minute your app is at `https://<your-username>.github.io/brawl-ap/`. Send that link to your friends.

## Using it
- Room address: e.g. `archipelago.gg:38281` (the port from the room page). Slot name: the `name:` in your YAML.
- It remembers your room and slot and reconnects by itself when you reopen it.
- Tap your name at the top twice to switch slots.

## Limits
- Rooms hosted on archipelago.gg work. A room you host yourself on your PC usually won't, because a
  secure (https) page can only reach rooms with secure websockets (wss). For those, use the Discord bot.
- iOS pauses web pages in the background, so the app reconnects when you come back to it. Traps that
  arrive while it's closed pop up the next time you open it.

## Updating
If the apworld changes (new brawlers), run `python build.py` and re-upload the `site` folder.