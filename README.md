# FX Fundamentals Pro
Research aid only. ECB = daily reference rates, not live quotes. Not trade signals.

## 1. Deploy backend (free Render)
1. Push this folder to GitHub. Render → New → Blueprint → select repo (uses `render.yaml`, rootDir `backend`).
2. Set `ALLOWED_ORIGINS` to your web-app origin (comma-separated; native app needs no CORS).
3. Check `https://<name>.onrender.com/api/health`. Free tier sleeps after idle; first call takes ~30s.

## 2. Run the app
```
npm install
npx expo install --fix          # aligns package versions with your Expo SDK
EXPO_PUBLIC_API_URL=https://<name>.onrender.com npx expo start
```
## 3. Build installable APK
1. Put your Render URL in `eas.json` → `build.preview.env.EXPO_PUBLIC_API_URL`.
2. `npm i -g eas-cli && eas login && eas build:configure`
3. `eas build -p android --profile preview` → download the .apk link, open on the phone, allow "install unknown apps".

## 4. Website
`npx expo export -p web` → deploy `dist/` as a Render Static Site (add its URL to `ALLOWED_ORIGINS`).

## Update (v13: Desk home screen)
- New default **Desk** tab: ranked currency board (score, bias, top 2 drivers), one BUY / SELL / WAIT call per pair with a one-line reason, daily brief, next-48h high-impact events.
- New endpoint `GET /api/board` (built from the existing scoring and signal engines; cached 5 min).
- Call-flip alerts: a local notification when a call changes on a pair in your open journal trades, on a new High-conviction call, or when a currency turns Bullish/Bearish. These fire while the app is running; true background push needs a push server.
- Forward track record: the app logs each day's calls and spot prices on the device and scores them 5 days later. The server backtest is shown separately and labelled as research.
- Files: `backend/server.js`, `backend/package.json` (rename `package_1.json`), root `App.js`, `app.json`.
- Tip: free Render sleeps when idle. Ping `/api/health` every 10 min with a free uptime monitor to avoid the ~30s cold start.

## Update (v8: economic calendar + countdown banner, pair deep-dive with CFTC COT, IST session bar; new endpoints /api/calendar, /api/cot)

## Update (v7: impact summary card per asset, High/Medium impact sections + filter pills, driver tags)

## Update (v6: more fundamentals fallbacks incl. Eurostat EA20/EA21, RBA CPI, IMF last resort; sports/entertainment news filter)

## Update (v5: asset filter pills (8 FX + XAUUSD, XAGUSD), Google News link resolution + more image feeds, asset-coloured fallback cards)

## Update (v4: Google-News-style News tab; /api/news now returns imageUrl, category, publishedAt, summary, tone)

## Update (v2)
Replace `App.js` and `backend/server.js` in your GitHub repo and commit; Render redeploys. New endpoint: `GET /api/fundamentals`.

## Notes
- RN has no native EventSource, so the app polls `/api/news` every 30s; `/api/news/stream` (SSE) serves web clients.
- Gold: FRED no longer publishes a free gold series reliably; the app shows "n/a" if upstream has none.
- Verify central-bank calendar URLs in `App.js` (BANKS) – they change occasionally.
