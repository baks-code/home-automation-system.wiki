<html>
<body>
<!--StartFragment--><html><head></head><body><h1>InteliSec — Home Automation &amp; Security System</h1>
<p><strong>InteliSec</strong> is a Raspberry Pi-based smart home security system that integrates motion detection, door monitoring, lighting control, and environmental sensing into a single web-accessible dashboard.</p>
<p>The system is live at <strong><a href="https://datacommunication.dpdns.org/">https://datacommunication.dpdns.org</a></strong> via a Cloudflare tunnel.</p>
<hr>
<h2>Wiki Pages</h2>

Page | Description
-- | --
Project Overview | Goals, features, and hardware list
System Architecture | How all the components talk to each other
Hardware Setup | Wiring the Pi, sensors, relay, and camera
Software Setup | Installing dependencies and running the servers
Web Dashboard | How the Node.js frontend works
GPIO Controller | The Python server managing pins and sensors
Motion Detection & Imaging | PIR sensor → image capture → Cloudinary upload
Door Sensor | Reed switch monitoring and event logging
Temperature & Humidity | DHT22 live readout
Database & Event History | SQLite schema and event logging
Deployment & Networking | Cloudflare tunnel, domain, and remote access
Security Notes | Session auth, secrets management


<hr>
<h2>Quick System Summary</h2>
<pre><code>Internet → Cloudflare Tunnel → Raspberry Pi (Node.js :8000)
                                      │
                                      └── HTTP → Python GPIO Server (:4000)
                                                      │
                                         ┌────────────┼────────────┐
                                      Light        PIR + Camera   Reed Switch
                                     (Relay)      (upload.py →   (Door open/close
                                                  Cloudinary)     → Node.js DB)
</code></pre></body></html><!--EndFragment-->
</body>
</html># InteliSec — Home Automation & Security System

**InteliSec** is a Raspberry Pi-based smart home security system that integrates motion detection, door monitoring, lighting control, and environmental sensing into a single web-accessible dashboard.

The system is live at **[https://datacommunication.dpdns.org/](https://datacommunication.dpdns.org)** via a Cloudflare tunnel.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Project Overview](https://claude.ai/chat/Project-Overview)](Project-Overview) | Goals, features, and hardware list |
| [[System Architecture](https://claude.ai/chat/System-Architecture)](System-Architecture) | How all the components talk to each other |
| [[Hardware Setup](https://claude.ai/chat/Hardware-Setup)](Hardware-Setup) | Wiring the Pi, sensors, relay, and camera |
| [[Software Setup](https://claude.ai/chat/Software-Setup)](Software-Setup) | Installing dependencies and running the servers |
| [[Web Dashboard](https://claude.ai/chat/Web-Dashboard)](Web-Dashboard) | How the Node.js frontend works |
| [[GPIO Controller](https://claude.ai/chat/GPIO-Controller)](GPIO-Controller) | The Python server managing pins and sensors |
| [[Motion Detection & Imaging](https://claude.ai/chat/Motion-Detection)](Motion-Detection) | PIR sensor → image capture → Cloudinary upload |
| [[Door Sensor](https://claude.ai/chat/Door-Sensor)](Door-Sensor) | Reed switch monitoring and event logging |
| [[Temperature & Humidity](https://claude.ai/chat/Temperature-Humidity)](Temperature-Humidity) | DHT22 live readout |
| [[Database & Event History](https://claude.ai/chat/Database)](Database) | SQLite schema and event logging |
| [[Deployment & Networking](https://claude.ai/chat/Deployment)](Deployment) | Cloudflare tunnel, domain, and remote access |
| [[Security Notes](https://claude.ai/chat/Security-Notes)](Security-Notes) | Session auth, secrets management |

---

## Quick System Summary

```
Internet → Cloudflare Tunnel → Raspberry Pi (Node.js :8000)
                                      │
                                      └── HTTP → Python GPIO Server (:4000)
                                                      │
                                         ┌────────────┼────────────┐
                                      Light        PIR + Camera   Reed Switch
                                     (Relay)      (upload.py →   (Door open/close
                                                  Cloudinary)     → Node.js DB)
```<html>
<body>
<!--StartFragment--><html><head></head><body><h1>InteliSec — Home Automation &amp; Security System</h1>
<p><strong>InteliSec</strong> is a Raspberry Pi-based smart home security system that integrates motion detection, door monitoring, lighting control, and environmental sensing into a single web-accessible dashboard.</p>
<p>The system is live at <strong><a href="https://datacommunication.dpdns.org/">https://datacommunication.dpdns.org</a></strong> via a Cloudflare tunnel.</p>
<hr>
<h2>Wiki Pages</h2>

Page | Description
-- | --
Project Overview | Goals, features, and hardware list
System Architecture | How all the components talk to each other
Hardware Setup | Wiring the Pi, sensors, relay, and camera
Software Setup | Installing dependencies and running the servers
Web Dashboard | How the Node.js frontend works
GPIO Controller | The Python server managing pins and sensors
Motion Detection & Imaging | PIR sensor → image capture → Cloudinary upload
Door Sensor | Reed switch monitoring and event logging
Temperature & Humidity | DHT22 live readout
Database & Event History | SQLite schema and event logging
Deployment & Networking | Cloudflare tunnel, domain, and remote access
Security Notes | Session auth, secrets management


<hr>
<h2>Quick System Summary</h2>
<pre><code>Internet → Cloudflare Tunnel → Raspberry Pi (Node.js :8000)
                                      │
                                      └── HTTP → Python GPIO Server (:4000)
                                                      │
                                         ┌────────────┼────────────┐
                                      Light        PIR + Camera   Reed Switch
                                     (Relay)      (upload.py →   (Door open/close
                                                  Cloudinary)     → Node.js DB)
</code></pre></body></html><!--EndFragment-->
</body>
</html># InteliSec — Home Automation & Security System

**InteliSec** is a Raspberry Pi-based smart home security system that integrates motion detection, door monitoring, lighting control, and environmental sensing into a single web-accessible dashboard.

The system is live at **[https://datacommunication.dpdns.org/](https://datacommunication.dpdns.org)** via a Cloudflare tunnel.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Project Overview](https://claude.ai/chat/Project-Overview)](Project-Overview) | Goals, features, and hardware list |
| [[System Architecture](https://claude.ai/chat/System-Architecture)](System-Architecture) | How all the components talk to each other |
| [[Hardware Setup](https://claude.ai/chat/Hardware-Setup)](Hardware-Setup) | Wiring the Pi, sensors, relay, and camera |
| [[Software Setup](https://claude.ai/chat/Software-Setup)](Software-Setup) | Installing dependencies and running the servers |
| [[Web Dashboard](https://claude.ai/chat/Web-Dashboard)](Web-Dashboard) | How the Node.js frontend works |
| [[GPIO Controller](https://claude.ai/chat/GPIO-Controller)](GPIO-Controller) | The Python server managing pins and sensors |
| [[Motion Detection & Imaging](https://claude.ai/chat/Motion-Detection)](Motion-Detection) | PIR sensor → image capture → Cloudinary upload |
| [[Door Sensor](https://claude.ai/chat/Door-Sensor)](Door-Sensor) | Reed switch monitoring and event logging |
| [[Temperature & Humidity](https://claude.ai/chat/Temperature-Humidity)](Temperature-Humidity) | DHT22 live readout |
| [[Database & Event History](https://claude.ai/chat/Database)](Database) | SQLite schema and event logging |
| [[Deployment & Networking](https://claude.ai/chat/Deployment)](Deployment) | Cloudflare tunnel, domain, and remote access |
| [[Security Notes](https://claude.ai/chat/Security-Notes)](Security-Notes) | Session auth, secrets management |

---

## Quick System Summary

```
Internet → Cloudflare Tunnel → Raspberry Pi (Node.js :8000)
                                      │
                                      └── HTTP → Python GPIO Server (:4000)
                                                      │
                                         ┌────────────┼────────────┐
                                      Light        PIR + Camera   Reed Switch
                                     (Relay)      (upload.py →   (Door open/close
                                                  Cloudinary)     → Node.js DB)
```