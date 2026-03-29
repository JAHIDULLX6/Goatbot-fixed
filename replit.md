# Goat Bot V2

A Facebook Messenger bot platform built with Node.js. Features a web dashboard for management, a permission system, and a wide range of commands.

## Tech Stack

- **Runtime:** Node.js 20.x
- **Bot Framework:** `@neoaz07/nkxfca` (unofficial Facebook Chat API)
- **Web Dashboard:** Express.js with Eta templates
- **Database:** SQLite (default) or MongoDB via Sequelize/Mongoose
- **Authentication:** Passport.js (local strategy)
- **Real-time:** Socket.IO

## Project Structure

- `index.js` — Entry point, spawns `Goat.js` and handles auto-restarts
- `Goat.js` — Main bot initialization
- `bot/login/login.js` — Facebook login logic (interactive on first run)
- `dashboard/app.js` — Express web dashboard (port 5000, binds 0.0.0.0)
- `config.json` — Main config (prefix, admins, database type, dashboard settings)
- `account.txt` — Facebook credentials (cookie/token/email) — fill before running
- `scripts/cmds/` — Bot commands
- `scripts/events/` — Bot event handlers
- `database/` — SQLite data and Sequelize models

## Configuration

1. **Facebook credentials:** Put cookie array, cookie string, or token in `account.txt`
   - Or set email/password in `config.json` under `facebookAccount`
2. **Dashboard port:** Set in `config.json` → `dashBoard.port` (default: 5000)
3. **Database:** Set in `config.json` → `database.type` (`sqlite` or `mongodb`)

## Running

```bash
node index.js
```

The app will prompt for Facebook login if `account.txt` is empty. Once logged in, the dashboard starts at port 5000.

## Workflow

- **Start application:** `node index.js` → port 5000 (webview)

## System Dependencies

The `canvas` npm package requires these system libraries (installed via Nix):
- `libuuid`, `cairo`, `pango`, `libjpeg`, `giflib`, `librsvg`, `pkg-config`
