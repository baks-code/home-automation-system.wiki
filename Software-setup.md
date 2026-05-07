<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Software Setup</h1>
<h2>Prerequisites</h2>
<ul>
<li>Raspberry Pi OS (Bullseye or later)</li>
<li>Node.js 18+</li>
<li>Python 3</li>
<li><code>rpicam-still</code> (comes with modern RPi OS)</li>
</ul>
<hr>
<h2>Project Location on the Pi</h2>
<p>All files live at:</p>
<pre><code>/home/bucks/.playground/homeServer/home-automation-system/
</code></pre>
<hr>
<h2>Clone the Repository</h2>
<pre><code class="language-bash">mkdir -p /home/bucks/.playground/homeServer
cd /home/bucks/.playground/homeServer
git clone https://github.com/&lt;your-username&gt;/home-automation-system.git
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
http-proxy-middleware | Available for proxying if needed


<p>The <code>.gitignore</code> already excludes <code>token.json</code>, <code>*.db</code>, and <code>.env</code>.</p>
<hr>
<h2>File Structure</h2>
<pre><code>/home/bucks/.playground/homeServer/home-automation-system/
├── server.js              # Node.js web server (port 8000)
├── piGPIO_controller.py   # Python GPIO HTTP server (port 4000)
├── upload.py              # Motion capture → Cloudinary uploader
├── temperature.py         # DHT22 one-shot reader
├── motion.py              # Standalone motion script (legacy)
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