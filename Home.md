=== Home ===

# InteliSec – Smart Home Automation System

**InteliSec** is a complete home automation and security dashboard.  
It runs on a **Raspberry Pi** and lets you control lights, monitor doors, detect motion (with photo capture), and view temperature/humidity – all from a single web interface.

✅ **Live access** (while the Pi is on):  
[https://datacommunication.dpdns.org](https://datacommunication.dpdns.org)  
*Powered by Cloudflare Tunnel + free dpdns domain.*

## System Overview

- **Node.js backend** (port 8000) – serves the web UI, handles authentication, SQLite logging, and API.
- **Python GPIO controller** (port 4000) – directly controls relays, reads sensors, and triggers the camera.
- **Motion detection** – PIR sensor + `upload.py` → saves images to **Cloudinary**.
- **Door monitoring** – reed switch logs every open/close event (only when enabled).
- **Temperature & humidity** – DHT22 sensor, always active.
- **Lighting control** – 5V relay + LED strip.

## Repository
[https://github.com/yourusername/yourrepo](https://github.com/yourusername/yourrepo)

## Wiki Contents
- [Hardware Setup](Hardware-Setup)
- [Software Architecture](Software-Architecture)
- [Installation & Setup](Installation-Setup)
- [Configuration](Configuration)
- [Usage Guide](Usage-Guide)
- [API Endpoints](API-Endpoints)
- [Troubleshooting](Troubleshooting)
- [Security Notes](Security-Notes)
- [Future Improvements](Future-Improvements)

---

=== Hardware Setup ===

# Hardware Setup

## Components Used
| Component | Model / Spec | Quantity |
|-----------|--------------|----------|
| Raspberry Pi | 2 or 3/4 (any with GPIO) | 1 |
| 8MP Camera Module | V2 | 1 |
| PIR Motion Sensor | HC-SR501 | 1 |
| DHT22 | Temperature & humidity | 1 |
| 5V Relay Module | 1‑channel | 1 |
| LED Strip | 5V or 12V (external supply) | 1 |
| Reed Switch (magnetic) | Normally open | 1 |
| Jumper wires | M/F, F/F | ~10 |

## Pin Connections (from `piGPIO_controller.py` & `temperature.py`)

| Component | GPIO (BCM) | Physical pin |
|-----------|------------|---------------|
| Relay (light) | GPIO 17 | Pin 11 |
| PIR sensor | GPIO 14 | Pin 8 |
| Reed switch (door) | GPIO 26 | Pin 37 |
| DHT22 data | GPIO 4 (board.D4) | Pin 7 |
| *Door lock (unused)* | GPIO 22 | Pin 15 |

> **Note:** The door lock output is defined but not used. You can ignore it.

## Wiring Details

### Relay (Light control)
- VCC → Raspberry Pi 5V
- GND → Pi GND
- IN → GPIO 17
- COM → LED strip positive (+)
- NO → external power supply positive (if LED > 500mA)
- LED negative → external supply GND **and** Pi GND (common ground)

### PIR Sensor (HC-SR501)
- VCC → 5V
- GND → GND
- OUT → GPIO 14

### Reed Switch (Door)
- One wire → GPIO 26
- Other wire → GND (internal pull‑up enabled in software)

### DHT22
- VCC → 3.3V
- DATA → GPIO 4 + **10kΩ pull‑up resistor** to 3.3V
- GND → GND

### Camera
- Attach ribbon cable to CSI port (between Ethernet and HDMI). Enable via `raspi-config`.

## Power Notes
- The Pi alone can power PIR, reed switch, DHT22, and the relay coil.
- For a high‑power LED strip, use an **external 5V/12V supply** and switch it with the relay contacts.

---

=== Software Architecture ===

# Software Architecture

InteliSec uses two separate servers that communicate over HTTP:

- **Node.js (Express)** – runs on port `8000`  
  Serves the web dashboard (`EJS` templates + static files).  
  Handles authentication (session‑based), SQLite logging, and forwards device actions to the Python GPIO server.

- **Python HTTP server** – runs on port `4000` (`piGPIO_controller.py`)  
  Directly controls GPIO pins, reads the DHT22, and monitors the PIR and reed switch in background threads.

## Process Flow

### 1. User Toggles a Device (e.g., Light ON)
- Frontend (`script.js`) sends `POST /action` to Node.js.
- Node.js forwards `GET /light/on` to Python server on port 4000.
- Python sets GPIO 17 LOW → relay closes → LED turns on.
- Node.js logs the event into `event_history.db` (SQLite).

### 2. Motion Detection → Cloudinary Upload
- `piGPIO_controller.py` monitors GPIO 14 in a loop.
- When motion is detected **and** motion sensor is enabled, it calls `upload.py`.
- `upload.py` captures an image (`rpicam-still`) and uploads it to **Cloudinary**.
- After upload, it sends a `POST /motion-event` to Node.js with the image’s **secure URL**.
- Node.js stores the event in the database (type `MOTION` with the Cloudinary URL).

### 3. Door Monitoring
- Reed switch on GPIO 26 is polled every 500ms.
- On state change (OPEN ↔ CLOSED), if door sensor is **enabled**, it sends `POST /door-event` to Node.js.
- Node.js logs `DOOR_OPENED` or `DOOR_CLOSED`.

### 4. Temperature Readout
- Dashboard requests `/temperature` from Node.js.
- Node.js forwards to Python’s `/temperature` endpoint (calls `temperature.py`).
- `temperature.py` reads DHT22 and returns `temp,hum` as plain text.

## Database Schema (`event_history.db`)

```sql
CREATE TABLE event_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    event_type TEXT NOT NULL,
    url TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);