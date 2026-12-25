# Break Point Snooker Club Management App

Full-stack Node.js + Express + SQLite application. Database persists on the server, not in the player's browser. Includes QR generation, table sessions, pricing, owner login, dashboard polling/realtime updates, session history filters, CSV export, notification feed, and mobile responsive UI.

## Run locally
1. Install Node.js 18+.
2. In this folder run `npm install`
3. Run `npm start`
4. Open `http://localhost:3000`

Initial owner credentials: `owner` / `ChangeMe123!`. Change these before any public deployment by setting environment variables:
- `OWNER_USER=your-username`
- `OWNER_PASSWORD=your-strong-password`
- `SESSION_SECRET=a-long-random-secret`
- `PUBLIC_URL=https://your-real-domain.com`
- `NODE_ENV=production`

The first run creates `db/club.sqlite`. Back up this file regularly.

## QR codes
The website generates 8 QR images from the active origin at `/api/qr/1` through `/api/qr/8`. Host the app first, then open the Owner Dashboard → QR codes → download/print. Set `PUBLIC_URL` to the public domain when behind a proxy.

## Notifications
The owner dashboard polls the backend for new events and can show browser notifications after permission is granted while the dashboard is open. For reliable push alerts while the owner is away/offline, configure a push provider/service worker or SMS/WhatsApp integration; this starter does not pretend browser notifications can deliver when the dashboard is closed.

## Security and production checklist
- Set strong owner credentials and SESSION_SECRET.
- Use HTTPS.
- Configure reverse proxy and secure cookies.
- Add rate limiting, CSRF protection, backups, and owner password change/reset before public deployment.
- SQLite is appropriate for a small single-server club. For multi-instance hosting, migrate to PostgreSQL.
- Owner-only APIs are session-authenticated. Player endpoints only permit starting/ending a session for a table; consider owner-mediated end-game or a per-table session token if you want to prevent strangers ending sessions by scanning a public QR.

## Features
- Exactly 8 tables and table query parameter QR routes.
- Fixed game rates: 8 Ball PKR 100, 10 Ball PKR 130, 15 Ball PKR 180, Century PKR 13/minute.
- One active session per table enforced by a partial unique database index.
- Start/end session endpoints; server calculates billing and elapsed minutes.
- Owner login/logout and protected reporting APIs.
- Dashboard stats, table cards, active sessions, session history filters, CSV export, notification event log.
- QR PNG downloads and print view.

## Testing note
This project is generated as a source deliverable; it has not been deployed to your club's public domain or tested across real devices/network conditions. Run locally and follow the production checklist before collecting real customer data or money.
