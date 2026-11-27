# The Coin SMP personal player widget

A transparent OBS Browser Source card for one player. The URL path selects the Minecraft name, for example `https://widget.coinsmp.xyz/Steve`.

## OBS setup

1. Add a Browser Source and enter `https://widget.coinsmp.xyz/PlayerName`.
2. Set a width and height that fit the player card, such as 760 × 190.
3. Open the source preview, click the gear at the lower-right, and change the API, visible stats, colors, opacity, font, spacing, and icons. Settings save in that browser profile for each player path.
4. If settings are difficult to click in OBS, open the same URL in a regular browser, edit settings there, and restart the OBS Browser Source. The settings are stored in that browser profile, so this only carries over if the browser profile is shared. OBS profiles are usually separate; settings can also be set in the OBS source browser itself.

The page checks the API every few seconds and displays the player's head, team, tier, online state, and selected stats. Unassigned/unknown API fields are safely omitted. The `404.html` fallback lets arbitrary player-name paths load on GitHub Pages.

## Local use

Open `index.html` directly for preview. The API may reject requests from `file://` due to browser CORS rules; use GitHub Pages or a local HTTP server for live stats.

