RHINOBOT iPhone PWA — FIRST APP BUILD

This is a front-end app prototype. It is NOT connected to MT5, a broker, live prices, or order execution. All account figures are illustrative. Demo/Live buttons change the display only. Live execution is intentionally locked.

Files:
- index.html: app dashboard
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline cache

Deploy:
1. Extract the ZIP on your computer.
2. Upload the contents of this folder to your Netlify site (manual deploy).
3. Open the site in Safari on iPhone.
4. Tap Share > Add to Home Screen.

Next engineering stage:
- Compile/test the MT5 EA on a demo account.
- Build an authenticated bridge service between the MT5 terminal and this app.
- Add secure account pairing, market data, order status, trade history and health checks.
- Keep live execution disabled until end-to-end demo validation and separate explicit authorization.

Never put MT5 passwords, investor passwords, API keys or broker credentials in the website files or chat.
