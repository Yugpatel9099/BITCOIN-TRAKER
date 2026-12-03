# Bitcoin Ledger

Track Bitcoin purchases in INR. Enter only a date and an amount; the app fetches that day's BTC price, calculates BTC received, and tracks live value and profit/loss.

## Files
index.html, styles.css, app.js, sw.js (offline), manifest.webmanifest, icon.svg, icon-192.png, icon-512.png

## Run locally
Service workers need http://, not file://. In this folder run:

    python3 -m http.server 8080

Open http://localhost:8080. (Or: `npx serve`.)

## Publish free on GitHub Pages
1. Create a new public repository on GitHub (e.g. `bitcoin-ledger`).
2. Upload every file in this folder to the repository root (Add file > Upload files > Commit).
3. Go to Settings > Pages. Under Build and deployment choose Source: Deploy from a branch, Branch: main, folder: / (root). Save.
4. After about a minute your app is live at https://YOUR-USERNAME.github.io/bitcoin-ledger/
5. On Android Chrome open that link, tap the menu and choose Install app (or Add to Home screen).

## Install on phone
Open the published HTTPS link in Chrome (Android) or Safari (iPhone: Share > Add to Home Screen).

## Data sources (free, no keys)
- Live price: CoinGecko, then Coinbase, then Binance x USD/INR. Refreshes every 60 s.
- Historical price: CoinGecko (recent ~365 days), then CryptoCompare (older dates).
- Historical prices are daily estimates (00:00 UTC), not the price you actually paid on an exchange. For exact figures, enter your own price with "Enter the price manually".

## Your data
Saved in this browser's LocalStorage only: device-specific, not synced, deleted if you clear site data. Use Data > Backup (JSON) regularly, and Restore on a new device.

## Updating after you change files
Bump `V` in sw.js (e.g. btc-ledger-v2) so installed apps pick up the new version.
