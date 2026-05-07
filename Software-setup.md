<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Software Setup</h1>
<h2>Prerequisites</h2>
<ul>
<li>Raspberry Pi OS</li>
<li>Node.js 18+</li>
<li>Python 3</li>
<li><code>rpicam-still</code> (comes with modern RPi OS)</li>
</ul>
<hr>
<h2>Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/&lt;your-username&gt;/home-automation-system.git
cd home-automation-system
</code></pre>
<hr>
<h2>Node.js Server Setup</h2>
<p>Install dependencies:</p>
<pre><code class="language-bash">npm install
</code></pre>
<p>Dependencies used:</p>

Package | Purpose
-- | --
express | Web framework
ejs | HTML templating
better-sqlite3 | SQLite database (synchronous)
bcrypt | Password hashing
express-session | Login session management
http-proxy-middleware | (available for proxying if needed)


<p>Start the server:</p>
<pre><code class="language-bash">node server.js
</code></pre>
<p>The server runs on <strong>port 8000</strong>. On first run it automatically creates the SQLite database (<code>event_history.db</code>) and the <code>users</code> and <code>event_history</code> tables.</p>
<hr>
<h2>Adding a User</h2>
<p>There is no registration page — users are created directly in the database. Open a Node.js REPL or a quick script:</p>
<pre><code class="language-js">const bcrypt = require('bcrypt');
const Database = require('better-sqlite3');
const db = new Database('event_history.db');

const hash = await bcrypt.hash('your-password', 10);
db.prepare("INSERT INTO users (username, password) VALUES (?, ?)").run('admin', hash);
</code></pre>
<hr>
<h2>Python GPIO Server Setup</h2>
<p>Install Python dependencies:</p>
<pre><code class="language-bash">pip3 install RPi.GPIO requests adafruit-circuitpython-dht board cloudinary
</code></pre>
<p>Start the GPIO controller:</p>
<pre><code class="language-bash">python3 piGPIO_controller.py
</code></pre>
<p>This starts an HTTP server on <strong>port 4000</strong> and launches two background threads:</p>
<ul>
<li><code>monitor_motion</code> — polls GPIO 14 for PIR state</li>
<li><code>monitor_door</code> — polls GPIO 26 for reed switch state</li>
</ul>
<blockquote>
<p>The GPIO server must be running before the Node.js server attempts any device actions.</p>
</blockquote>
<hr>
<h2>Running Both Servers Together</h2>
<p>For development, open two terminal sessions:</p>
<pre><code class="language-bash"># Terminal 1
python3 piGPIO_controller.py

# Terminal 2
node server.js
</code></pre>
<p>For production, consider using <code>systemd</code> services or <code>pm2</code> to keep both processes alive after reboot.</p>
<hr>
<h2>Environment and Secrets</h2>
<p>Sensitive values are <strong>not</strong> stored in environment variables in the current version. The following should be moved to a <code>.env</code> file before sharing the repository publicly:</p>
<ul>
<li><code>server.js</code> → session secret (<code>'super-secret-key-will-be-this-one'</code>)</li>
<li><code>upload.py</code> → Cloudinary <code>api_key</code> and <code>api_secret</code></li>
</ul>
<p>The <code>.gitignore</code> already excludes <code>token.json</code> and <code>.env</code>.</p>
<hr>
<h2>File Structure</h2>
<pre><code>├── server.js              # Node.js web server
├── piGPIO_controller.py   # Python GPIO HTTP server
├── upload.py              # Motion capture → Cloudinary uploader
├── temperature.py         # DHT22 one-shot reader
├── motion.py              # Standalone motion script (legacy/test)
├── test.py                # Google OAuth token generator (legacy)
├── package.json
├── event_history.db       # SQLite database (gitignored)
├── public/
│   ├── script.js          # Dashboard frontend JS
│   └── style.css
└── views/
    ├── login.ejs
    ├── dashboard.ejs
    └── history.ejs
</code></pre></body></html><!--EndFragment-->
</body>
</html>