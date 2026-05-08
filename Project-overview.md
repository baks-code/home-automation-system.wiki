<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Overview</h1>
<p>InteliSec is a data communications project that turns a Raspberry Pi 2 into a smart home security hub. Rather than relying on disconnected apps or continuous video recording, it offers a unified web dashboard where each sensor can be independently enabled or disabled, reducing unnecessary data storage and power consumption.</p>
<hr>
<h2>Problem Statement</h2>
<p>Most security setups are fragmented, a separate app for lights, another for cameras, and no unified view. Continuous recording also generates enormous amounts of redundant footage. InteliSec solves both problems with a single dashboard and event-driven capture.</p>
<hr>
<h2>Features</h2>
<h3>🔦 Lighting Control</h3>
<p>A 5V relay controls an LED strip. The user can toggle it on or off from the dashboard. Every state change is logged to the database with a timestamp.</p>
<h3>🚪 Door Monitoring</h3>
<p>A magnetic reed switch tracks the physical state of a door.</p>
<ul>
<li><strong>Enabled:</strong> Every open/close event is recorded in the database.</li>
<li><strong>Disabled:</strong> Sensor is ignored, no logs generated.</li>
</ul>
<h3>📸 Motion-Activated Imaging</h3>
<p>A PIR sensor (HC-SR501) triggers the 8MP RPi Camera when motion is detected.</p>
<ul>
<li><strong>Enabled:</strong> When motion is detected -> captures a still image -> uploads it to <strong>Cloudinary</strong> -> posts the image URL to the web server and saved to the database. Used for html src to display in the History tab.</li>
<li><strong>Disabled:</strong> Pipeline is completely inactive.</li>
</ul>
<blockquote>
<p><strong>Note:</strong> The project originally used Google Drive for image storage. It was switched to Cloudinary because Cloudinary provides a direct <code>https://</code> URL that can be embedded directly in an <code>&lt;img&gt;</code> tag — Google Drive's sharing URLs do not render inline in browsers without workarounds.</p>
</blockquote>
<h3>🌡️ Temperature &amp; Humidity</h3>
<p>A DHT22 sensor provides a passive, always-on readout of current room temperature and humidity on the dashboard. This sensor cannot be toggled off — it is a read-only ambient monitor.</p>
<hr>
<h2>Hardware List</h2>

Component | Role
-- | --
Raspberry Pi 2 | Main server and GPIO controller
8MP RPi Camera Module V2 | Captures motion images
PIR Sensor (HC-SR501) | Motion trigger
DHT22 Sensor | Temperature and humidity
5V Relay | Controls LED strip power
LED Strip Lights | Controllable room lighting
Reed Switch | Door/window open-close detection
Jumper Wires | GPIO connections

</body></html><!--EndFragment-->
</body>
</html>