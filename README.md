# BusPass Cloud - Mini Project (Ask 3)

## Run in VS Code
**Option A - quickest:** open `public/index.html`, right-click > "Open with Live Server"
(install the "Live Server" extension), or just double-click the file to open it in a browser.

**Option B - with Node.js server:**
1. Install Node.js (https://nodejs.org), then open this folder in VS Code.
2. Open the terminal (Ctrl + `) and run: `npm start`
3. Visit http://localhost:3000  (health check: http://localhost:3000/health)

## Demo flow
1. Book: pick route, category, seats > OTP (shown on screen) > ticket with live code.
2. Conductor tab: enter ticket code + live code > approved. Scan again > flagged as reused.
3. Live Ops: traffic slider, load test, crash a server.
4. Admin: Simulate tampering > Audit all tickets > fraud log > self-tests.

## Deploy to the cloud (free tier)
Push to GitHub, then create a Web Service on Render/Railway: build = none, start = `npm start`.
Set the health check path to `/health`.

Note: tickets are stored in the browser (localStorage) to simulate the database.
