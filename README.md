<h1><sub><img src="./assets/witchlist-icon.png" width="28" height="28" align="middle" alt=""></sub>&nbsp;Witchlist — Twitch stream catalog</h1>

Witchlist is an extension for Chrome and Firefox that helps you find live Twitch streams and keep track of your favorite channels. **Witchlist Full** loads the catalog from CommanderRoot without a Twitch account. If the catalog is unavailable, Witchlist can use the official Twitch API when you’re signed in.

![Witchlist in dark mode showing Dota 2 stream previews](./assets/witchlist-dark.png)

## Download and install

### Chrome

Requires **Google Chrome 109 or later**.

1. Open **Releases** on the repository homepage. Select the release marked **Latest** and download `witchlist-full-vX.Y.Z.zip` from **Assets**.
2. Extract the ZIP to a folder. Chrome will load the extension from that folder.
3. Enter `chrome://extensions` in Chrome's address bar and turn on **Developer mode**.
4. Click **Load unpacked** and select the folder containing `manifest.json`.
5. Open Witchlist from Chrome's **Extensions** menu. Choose a category and your preferred stream languages, then click **Refresh now** in the catalog.

### Firefox

Requires **Firefox 140 or later**.

1. Download `witchlist-full-firefox-vX.Y.Z.zip` from the latest release's **Assets**.
2. Open `about:debugging` and select **This Firefox**.
3. Click **Load Temporary Add-on** and select the ZIP file.

The temporary add-on is removed when Firefox restarts. Permanent installation requires a Mozilla-signed XPI.

## Features

- Filter streams in a category by language, tag, title keywords, and viewer count. Sort by viewer count in either direction.
- Favorite or block channels. Witchlist hides blocked channels from its catalog and from recommendations on Twitch.
- Subscribe to channels within Witchlist without a Twitch account. Witchlist checks which channels are live and can notify you when they go live.
- Open a channel's chat in a separate tab. In Twitch chat, Witchlist can hide messages from blocked users, mask profanity, and suggest messages you send often.

## Update

In Chrome, extract the new ZIP into the same folder, replacing the existing files. On `chrome://extensions`, click the circular reload arrow on the Witchlist card. In Firefox, load the new ZIP through **This Firefox** in `about:debugging`. Refresh any open Twitch tabs.
