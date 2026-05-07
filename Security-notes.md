<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security Notes</h1>
<p>InteliSec is a publicly accessible system (exposed via Cloudflare Tunnel), so basic security measures have been applied. This page documents what is in place and what should be improved before treating this as a production system.</p>
<hr>
<h2>What Is Currently Secured</h2>
<h3>Authentication</h3>
<ul>
<li>All routes except <code>/login</code> are protected by the <code>requireAuth</code> middleware</li>
<li>Unauthenticated requests are redirected to <code>/login</code></li>
<li>Passwords are hashed with <strong>bcrypt</strong> (never stored as plain text)</li>
</ul>
<h3>Session Management</h3>
<ul>
<li>Sessions use <code>express-session</code> with a rolling <strong>5-minute timeout</strong></li>
<li><code>resave: false</code> and <code>saveUninitialized: false</code> prevent unnecessary session writes</li>
<li>Session cookie is not marked <code>secure: true</code> (see known issues below)</li>
</ul>
<h3>Internal Service Isolation</h3>
<ul>
<li>The Python GPIO server runs on <strong>port 4000, localhost only</strong></li>
<li>It is never directly reachable from the internet — only Node.js on the same machine can call it</li>
<li>Cloudflare Tunnel only exposes port 8000</li>
</ul>
<hr>
<h2>Known Issues / Things To Fix</h2>
<h3>Hardcoded Secrets</h3>
<p>The following values are hardcoded in source files and should be moved to a <code>.env</code> file:</p>

File | Secret
-- | --
server.js | Session secret: 'super-secret-key-will-be-this-one'
upload.py | Cloudinary api_key and api_secret


<p>Use the <code>dotenv</code> package for Node.js and <code>python-dotenv</code> for Python.</p>
<h3>Session Cookie Not Marked Secure</h3>
<p>In <code>server.js</code>, <code>cookie.secure</code> is set to <code>false</code>. Since the site is served over HTTPS via Cloudflare, this should be <code>true</code> to ensure the session cookie is only sent over encrypted connections:</p>
<pre><code class="language-js">cookie: {
    secure: true,  // change from false
    maxAge: 5 * 60 * 1000
}
</code></pre>
<h3>No Rate Limiting on Login</h3>
<p>The <code>/login</code> POST route has no brute-force protection. Adding <code>express-rate-limit</code> would prevent automated password guessing.</p>
<h3><code>token.json</code> Was Committed</h3>
<p>An OAuth token file (<code>token.json</code>) from the old Google Drive integration was present in the repo. It has been added to <code>.gitignore</code>. If it was ever pushed to the public repo, the token should be revoked in the Google Cloud Console.</p>
<h3>No HTTPS Between Node.js and GPIO Server</h3>
<p>Internal communication between Node.js and the Python server is plain HTTP over localhost. This is acceptable since both services run on the same machine, but worth noting.</p>
<hr>
<h2>.gitignore Coverage</h2>
<p>The <code>.gitignore</code> excludes:</p>
<ul>
<li><code>node_modules/</code></li>
<li><code>*.db</code> / <code>*.sqlite</code> — database files with event history</li>
<li><code>.env</code> — environment variables</li>
<li><code>token.json</code> — OAuth credentials</li>
<li><code>__pycache__/</code> and compiled Python files</li>
</ul></body></html><!--EndFragment-->
</body>
</html>