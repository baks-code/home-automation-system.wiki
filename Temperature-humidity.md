<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Temperature &amp; Humidity</h1>
<p>The DHT22 sensor provides a live readout of room temperature and humidity on the dashboard. Unlike the other sensors, it cannot be toggled — it is always active as a passive environmental monitor.</p>
<hr>
<h2>How It Works</h2>
<p>The dashboard calls <code>GET /temperature</code> on page load. Node.js forwards this to the Python GPIO server at <code>GET http://127.0.0.1:4000/temperature</code>, which runs <code>temperature.py</code> as a subprocess and returns its stdout.</p>
<p><code>temperature.py</code> reads the sensor once and prints a single line:</p>
<pre><code>22.5,61.0
</code></pre>
<p>(temperature in °C, humidity in %)</p>
<p>Node.js splits the string on the comma and returns JSON:</p>
<pre><code class="language-json">{ "temperature": 22.5, "humidity": 61.0 }
</code></pre>
<p>The dashboard renders these into the header widget.</p>
<hr>
<h2>Retry Logic</h2>
<p>The DHT22 occasionally returns errors due to timing sensitivity. Node.js retries up to <strong>5 times</strong> with a 500ms delay between attempts before giving up and returning a 500 error. The dashboard shows <code>-°C</code> and <code>-%</code> if all retries fail.</p>
<pre><code class="language-js">for (let i = 0; i &lt; MAX_RETRIES; i++) {
    // fetch from GPIO server
    // if "error" or no comma in response → retry
}
</code></pre>
<hr>
<h2>Sensor Code (<code>temperature.py</code>)</h2>
<pre><code class="language-python">import board
import adafruit_dht

sensor = adafruit_dht.DHT22(board.D4)

try:
    temp = sensor.temperature
    hum  = sensor.humidity
    print(f"{temp},{hum}")
except RuntimeError as e:
    print("error", flush=True)
    exit(1)
finally:
    sensor.exit()
</code></pre>
<p>The <code>sensor.exit()</code> in the <code>finally</code> block is important — it releases the GPIO pin so repeated calls don't leave it locked.</p>
<hr>
<h2>Wiring</h2>

DHT22 Pin | Raspberry Pi
-- | --
VCC | 3.3V
GND | GND
DATA | GPIO 4 (Pin 7)


<p>Uses the <code>adafruit-circuitpython-dht</code> library with the <code>board</code> module for pin abstraction.</p>
<hr>
<h2>Notes</h2>
<ul>
<li>Temperature is always in <strong>°C</strong></li>
<li>The sensor is read fresh on every dashboard load — there is no caching or polling loop</li>
<li>The DHT22 has a minimum sampling interval of ~2 seconds; the retry loop accounts for this</li>
</ul></body></html><!--EndFragment-->
</body>
</html>