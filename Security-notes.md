<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security Notes</h1>
<p>InteliSec is a publicly accessible system (exposed via Cloudflare Tunnel), so basic security measures have been applied.</p>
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