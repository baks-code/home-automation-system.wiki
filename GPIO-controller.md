<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GPIO Controller</h1>
<p><code>piGPIO_controller.py</code> is the Python HTTP server that runs on <strong>port 4000</strong> and acts as the bridge between the Node.js web server and the physical hardware on the Raspberry Pi.</p>
<hr>
<h2>Responsibilities</h2>
<ul>
<li>Expose HTTP endpoints that Node.js calls to control hardware</li>
<li>Run a background thread to continuously monitor the PIR motion sensor</li>
<li>Run a background thread to continuously monitor the reed switch (door)</li>
<li>Execute <code>temperature.py</code> on demand when a temperature reading is requested</li>
</ul>
<hr>
<h2>HTTP Endpoints</h2>

Method | Path | Action
-- | -- | --
GET | / | Health check — returns GPIO Server Running
GET | /light/on | Drives GPIO 17 LOW → turns relay/LED on
GET | /light/off | Drives GPIO 17 HIGH → turns relay/LED off
GET | /motion/on | Sets motion_enabled = True
GET | /motion/off | Sets motion_enabled = False
GET | /door/on | Sets door_sensor_enabled = True
GET | /door/off | Sets door_sensor_enabled = False
GET | /temperature | Runs temperature.py as subprocess, returns {temp},{humidity}


<blockquote>
<p>This server listens on <code>0.0.0.0:4000</code> but is only ever called from <code>127.0.0.1</code> by Node.js. It is not exposed to the internet.</p>
</blockquote>
<hr>
<h2>Background Threads</h2>
<p>Two daemon threads start automatically when the server launches.</p>
<h3><code>monitor_motion</code></h3>
<p>Polls GPIO 14 every 0.5 seconds. When <code>motion_enabled</code> is <code>True</code> and a LOW→HIGH transition is detected:</p>
<ol>
<li>Sets <code>motion_state = True</code></li>
<li>Checks that the 10-second cooldown has passed and no upload is currently running</li>
<li>Spawns <code>upload.py</code> as a background subprocess (<code>subprocess.Popen</code>)</li>
<li>Updates <code>last_capture_time</code></li>
</ol>
<p>When the signal returns LOW, <code>motion_state</code> is cleared.</p>
<h3><code>monitor_door</code></h3>
<p>Polls GPIO 26 every 0.5 seconds. On any state change:</p>
<ol>
<li>Updates <code>door_physical_state</code> (<code>"OPEN"</code> or <code>"CLOSED"</code>)</li>
<li>If <code>door_sensor_enabled</code> is <code>True</code>, POSTs to <code>http://127.0.0.1:8000/door-event</code> with the new status</li>
<li>Node.js logs the event to the database</li>
</ol>
<p>The door thread always tracks physical state regardless of whether the sensor is enabled — it just only reports to Node.js when enabled.</p>
<hr>
<h2>PIN Configuration</h2>
<pre><code class="language-python">PIN_LIGHT      = 17   # 5V Relay output (active LOW)
PIN_MOTION     = 14   # PIR sensor input (pull-down)
PIN_DOOR_LOCK  = 22   # Reserved
PIN_REED_SWITCH = 26  # Reed switch input (pull-up)
</code></pre>
<hr>
<h2>Starting the Server</h2>
<pre><code class="language-bash">python3 piGPIO_controller.py
</code></pre>
<p>The server must be running before any device actions are triggered from the dashboard. If Node.js tries to call port 4000 and nothing is listening, it returns <code>{ success: false, message: "Device unreachable" }</code> to the browser.</p></body></html><!--EndFragment-->
</body>
</html>