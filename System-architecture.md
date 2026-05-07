<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Architecture</h1>
<p>InteliSec runs two servers on the Raspberry Pi and uses Cloudflare to expose the dashboard to the internet.</p>
<hr>
<h2>Component Map</h2>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                        Internet                             │
│            https://datacommunication.dpdns.org              │
└───────────────────────┬─────────────────────────────────────┘
                        │  Cloudflare Tunnel
┌───────────────────────▼─────────────────────────────────────┐
│                   Raspberry Pi 2                            │
│                                                             │
│  ┌──────────────────────────────┐                           │
│  │  Node.js Web Server :8000    │  (server.js)              │
│  │  - Serves EJS dashboard      │                           │
│  │  - Session auth (bcrypt)     │                           │
│  │  - Writes events to SQLite   │                           │
│  │  - Proxies GPIO commands     │                           │
│  └──────────────┬───────────────┘                           │
│                 │ HTTP fetch to :4000                        │
│  ┌──────────────▼───────────────┐                           │
│  │  Python GPIO Server :4000    │  (piGPIO_controller.py)   │
│  │  - Controls GPIO pins        │                           │
│  │  - Background motion thread  │                           │
│  │  - Background door thread    │                           │
│  │  - Runs temperature.py       │                           │
│  └──────────────┬───────────────┘                           │
│                 │ subprocess / GPIO                          │
│  ┌──────────────▼───────────────┐                           │
│  │  Hardware Layer              │                           │
│  │  - Relay → LED Strip         │                           │
│  │  - PIR Sensor (GPIO 14)      │                           │
│  │  - Reed Switch (GPIO 26)     │                           │
│  │  - DHT22 (GPIO 4)            │                           │
│  │  - RPi Camera                │                           │
│  └──────────────────────────────┘                           │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Data Flow: Motion Event</h2>
<pre><code>PIR detects motion
      │
      ▼
piGPIO_controller.py (monitor_motion thread)
      │  subprocess
      ▼
upload.py
  1. rpicam-still → temp_image.jpg
  2. Cloudinary upload → secure_url
  3. POST /motion-event {image_link: url}
      │
      ▼
Node.js /motion-event handler
  → INSERT INTO event_history (event_type='MOTION', url=...)
</code></pre>
<h2>Data Flow: Door Event</h2>
<pre><code>Reed switch state changes
      │
      ▼
piGPIO_controller.py (monitor_door thread)
  → POST /door-event {status: 'OPEN'|'CLOSED'}
      │
      ▼
Node.js /door-event handler
  → INSERT INTO event_history (event_type='DOOR_OPENED'|'DOOR_CLOSED')
</code></pre>
<h2>Data Flow: Toggle Command</h2>
<pre><code>User clicks toggle on dashboard
      │
      ▼
Browser → POST /action {device_ID, new_State}
      │
      ▼
Node.js /action handler
  → fetch http://127.0.0.1:4000/light/on  (or off, motion/on, door/on...)
  → INSERT INTO event_history (event_type='LIGHT_ON'...)
  → return {success: true}
</code></pre>
<hr>
<h2>Ports Summary</h2>

Port | Service
-- | --
8000 | Node.js web server (public-facing via Cloudflare)
4000 | Python GPIO HTTP server (internal only, localhost)


<p>The Python GPIO server is <strong>never exposed to the internet</strong> — only Node.js talks to it via localhost.</p></body></html><!--EndFragment-->
</body>
</html>