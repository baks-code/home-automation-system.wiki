<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hardware Setup</h1>
<p>This page covers physical wiring and initial hardware configuration.</p>
<hr>
<h2>Raspberry Pi Connection</h2>
<p>The Pi is connected to the home router via <strong>ethernet</strong> for a stable, low-latency connection. Wi-Fi was avoided for reliability in a server context.</p>
<hr>
<h2>GPIO Wiring Reference (BCM numbering)</h2>
<h3>5V Relay (Light Control)</h3>

Relay Pin | Pi Connection
-- | --
VCC | 5V (Pin 2)
GND | GND
IN | GPIO 17 (Pin 11)


<p>Uses the <code>adafruit_dht</code> library via the <code>board</code> module.</p>
<h3>RPi Camera Module V2</h3>
<p>Connected to the dedicated <strong>CSI camera port</strong> on the Pi. Images are captured using <code>rpicam-still</code> (the modern replacement for <code>raspistill</code>).</p>
<hr>
<h2>Physical Images</h2>
<h3>Motion sensor mounted in corner</h3>
<p><em>(See <code>image.jpg</code> / <code>temp_image.jpg</code> in repo for sample captured images)</em></p>
<p>The camera is mounted in a ceiling corner pointing down toward the door area. The PIR sensor is positioned nearby for consistent trigger coverage.</p>
<hr>
<h2>Checklist: Verifying Components</h2>
<p>Before running the software, confirm each component works:</p>
<ul>
<li>[ ] Relay: toggles LED strip when GPIO 17 is driven LOW</li>
<li>[ ] PIR: outputs HIGH on GPIO 14 when motion detected (after warmup)</li>
<li>[ ] Reed switch: reads HIGH (open) when magnet removed, LOW (closed) when magnet present</li>
<li>[ ] DHT22: <code>python3 temperature.py</code> prints <code>{temp},{humidity}</code> without error</li>
<li>[ ] Camera: <code>rpicam-still -o test.jpg</code> saves an image file</li>
</ul></body></html><!--EndFragment-->
</body>
</html>