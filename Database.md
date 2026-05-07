<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Database &amp; Event History</h1>
<p>InteliSec uses <strong>SQLite</strong> via the <code>better-sqlite3</code> Node.js package. The database file is <code>event_history.db</code> and is created automatically on first server startup.</p>
<hr>
<h2>Schema</h2>
<h3><code>users</code></h3>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS users (
    id       INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE,
    password TEXT   -- bcrypt hash
);
</code></pre>
<h3><code>event_history</code></h3>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS event_history (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    event_type TEXT NOT NULL,
    url        TEXT,               -- Cloudinary image URL (nullable)
    timestamp  DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_timestamp ON event_history(timestamp);
</code></pre>
<hr>
<h2>Event Types</h2>

event_type | Trigger
-- | --
MOTION | PIR sensor detected motion; url column holds Cloudinary image link
DOOR_OPENED | Reed switch transitioned to OPEN
DOOR_CLOSED | Reed switch transitioned to CLOSED
LIGHT_ON | User toggled main light on from dashboard
LIGHT_OFF | User toggled main light off from dashboard
MOTION_ENABLED | User enabled the motion sensor from dashboard
MOTION_DISABLED | User disabled the motion sensor from dashboard
DOOR_ENABLED | User enabled the door sensor from dashboard
DOOR_DISABLED | User disabled the door sensor from dashboard


<hr>
<h2>Querying Events</h2>
<p>The dashboard shows the <strong>4 most recent events</strong>:</p>
<pre><code class="language-sql">SELECT * FROM event_history ORDER BY timestamp DESC LIMIT 4;
</code></pre>
<p>The History page shows up to <strong>50 events</strong>:</p>
<pre><code class="language-sql">SELECT * FROM event_history ORDER BY timestamp DESC LIMIT 50;
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li><code>better-sqlite3</code> is synchronous, which simplifies the Node.js code — no async/await needed for DB operations.</li>
<li>The <code>event_history.db</code> file is excluded from Git via <code>.gitignore</code> to avoid committing potentially sensitive log data.</li>
<li>The <code>url</code> field is <code>NULL</code> for all non-image events (lights, door, sensor toggles).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>