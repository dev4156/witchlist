# Witchlist Privacy Policy

Last updated December 11, 2026

This policy applies to Witchlist Lite for Chrome and Witchlist Full for Chrome and Firefox. Witchlist helps you find live Twitch streams, follow channels, and customize Twitch chat. You can browse the Full catalog without signing in to Twitch.

## Information Witchlist handles

- **Subscriptions and preferences.** Witchlist stores your settings, filters, favorite channels, blocked channels, subscriptions, and the results of recent subscription checks. If you enable desktop notifications, your browser can display the name of a channel that went live and its stream title when available.
- **Public stream data.** Witchlist stores the most recently loaded catalog or an imported catalog snapshot. It caches images such as stream previews to display them again without making the same request each time.
- **Twitch chat.** Witchlist processes chat messages locally to apply filters. It stores your blocked chat users, custom profanity filters, and the text and frequency of messages you send so that it can suggest messages you use often. Witchlist does not retain the text of other users’ chat messages.
- **Twitch sign-in.** If you sign in, Witchlist stores your OAuth access token, Twitch user ID and login, and the IDs of channels you follow. The token lets Witchlist use the official Twitch API for the catalog, subscription checks, followed channels, and updates you make to your Twitch block list from the chat tools.
- **Import and export.** Witchlist reads backups that you select and saves exports as local JSON files. An export includes settings, lists, and chat message statistics. It also includes your Twitch access token if you are signed in and the current catalog if you choose to include it. Keep exported files private. Witchlist validates an imported token with Twitch before using it.

Witchlist keeps extension data in your browser’s local extension storage, IndexedDB, and Cache Storage. Witchlist has no developer-operated backend, cloud sync, advertising, or analytics. The developer does not receive your settings, lists, chat messages, Twitch credentials, or usage data from the extension.

## Requests to Twitch and CommanderRoot

Witchlist sends HTTPS requests directly from your browser to Twitch. It uses `api.twitch.tv` for official API requests, `id.twitch.tv` for sign-in and token validation or revocation, and Twitch’s CDN at `static-cdn.jtvnw.net` for images and public stream previews. Background subscription checks send subscribed channel names to Twitch. Without sign-in, Witchlist checks whether a channel is live using its public preview. With sign-in, official API requests use your access token. Twitch can receive the requested URL and standard connection information such as your IP address. [Twitch Privacy Notice](https://legal.twitch.com/en/legal/privacy-notice/)

Witchlist Full retrieves public stream catalog pages from `twitch-tools.rootonline.de`, a service operated by CommanderRoot. Catalog requests can include your selected category, stream languages, and viewer-count range. CommanderRoot can receive those parameters and standard connection information such as your IP address. Witchlist leaves cookies and Twitch credentials out of requests to CommanderRoot. [CommanderRoot’s stream catalog](https://twitch-tools.rootonline.de/channel_previews.php)

When you open a stream or chat from Witchlist, your browser connects to Twitch. Twitch’s privacy policy applies to that connection.

## Retention and your controls

- Witchlist replaces its saved catalog when it loads a new one. It refreshes cached previews as the catalog or live status changes.
- You can remove individual subscriptions, turn off background subscription checks, and turn off desktop notifications in the extension settings.
- Signing out removes your Twitch token and followed-channel data from Witchlist and requests token revocation from Twitch. **Reset everything** clears your local settings, filters, and lists and signs you out.
- Uninstalling Witchlist removes its local extension data. Exported files stay where you saved them until you delete them.

## Chrome Web Store Limited Use

For Chrome Web Store releases, Witchlist’s use of user data complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. Witchlist uses this data to provide and maintain the Twitch catalog and its related features. Witchlist does not sell user data or use it for advertising or credit decisions. [Chrome Web Store Limited Use policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

## Contact

For questions about this policy or how Witchlist handles data, email [software4156@gmail.com](mailto:software4156@gmail.com).
