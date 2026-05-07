# Web Dashboard

The InteliSec dashboard is a dark-mode web interface built with **Express + EJS** on the backend and **Tailwind CSS + vanilla JS** on the frontend.

---

## Pages

### `/login`
A minimal login form that authenticates against bcrypt-hashed passwords stored in SQLite. Sessions expire after **5 minutes of inactivity** (rolling timeout). All other routes redirect to `/login` if no session is found.

### `/dashboard`
The main control panel. Shows:
- Live temperature and humidity (fetched from `/temperature` on page load)
- Toggle cards for Main Light, Motion Sensor, and Door Sensor
- The 4 most recent events from the database

### `/history`
A full event log showing up to 50 recent events in a searchable, paginated DataTables table. The most recent motion capture with an image is displayed as a hero image at the top of the page. Clicking any row with an image opens a modal preview.

---

## Device Toggle Flow

Toggling a device on the dashboard goes through a confirmation modal before any action is sent. This prevents accidental taps.

```
User clicks card/toggle
        │
        ▼
  requestToggle(device)  ← opens modal with correct label and action text
        │
  User clicks Confirm
        │
        ▼
  confirmToggle() → applyToggle(device)
        │
        ▼
  POST /action { device_ID, new_State }
        │
        ▼
  Node.js fetches GPIO server, logs event, responds {success: true}
        │
        ▼
  UI updates: toggle pill, card glow, badge text
```

If the fetch fails or the GPIO server is unreachable, the UI shows an alert and does **not** update state.

---

## State Restoration

On page load, `script.js` calls `GET /devices-state`. The server returns the current in-memory `devicesState` object. The frontend then calls `restoreDeviceState()` for each device to sync the toggle visuals without requiring a page reload.

> Note: `devicesState` is held in Node.js memory, so it resets to all-off if the server restarts. The GPIO hardware state is not read back on startup.

---

## Temperature Widget

On load, the dashboard fetches `GET /temperature`. The Node.js route retries the Python GPIO server up to 5 times with 500ms delays (to handle brief sensor errors). The response is `{ temperature: 22.5, humidity: 61.0 }` and the values are rendered into the header widget.

---

## Design System

The UI uses a custom dark Material Design 3 color palette with:
- Primary: `#2962ff` (blue)
- Background: `#050507` (near-black)
- Glass-panel cards with `backdrop-filter: blur(24px)`
- Ambient radial gradient blobs in corners
- Blue glow effect on active/ON cards

Typography is **Inter** throughout. Icons are **Material Symbols Outlined** from Google Fonts.