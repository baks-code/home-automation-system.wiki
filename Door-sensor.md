<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Door Sensor</h1>
<p>The door sensor uses a <strong>magnetic reed switch</strong> connected to GPIO 26 to track whether a door is physically open or closed.</p>
<hr>
<h2>How a Reed Switch Works</h2>
<p>A reed switch is a pair of metal contacts that close when a magnet is brought near them. In this setup:</p>
<ul>
<li>Magnet attached to the <strong>door</strong></li>
<li>Reed switch mounted on the <strong>door frame</strong></li>
<li>When door is <strong>closed</strong>: magnet is near the switch → contacts close → reads <code>0</code> (LOW)</li>
<li>When door is <strong>open</strong>: magnet moves away → contacts open → reads <code>1</code> (HIGH)</li>
</ul>
<p>The Pi's internal <strong>pull-up resistor</strong> (<code>GPIO.PUD_UP</code>) keeps the line HIGH by default, so an open circuit (door open) reads as <code>1</code>.</p>
<hr>
<h2>Enabling / Disabling</h2>
<p>The door sensor can be toggled from the dashboard. This controls whether events are <strong>logged</strong> — the physical state is always being read.</p>
<ul>
<li><strong>Enabled:</strong> every open/close transition is Posted to Node.js and recorded in the database</li>
<li><strong>Disabled:</strong> physical state is still tracked internally but nothing is logged or reported</li>
</ul>
<hr>
<h2>Event Flow</h2>
<pre><code>Door opens (magnet moves away)
        │
        ▼
GPIO 26 reads HIGH (1)
        │
        ▼
monitor_door thread detects state change
        │
        ▼ (only if door_sensor_enabled = True)
POST http://127.0.0.1:8000/door-event
     { "status": "OPEN" }
        │
        ▼
Node.js inserts: event_type = 'DOOR_OPENED'

Door closes → same flow → event_type = 'DOOR_CLOSED'
</code></pre>
<hr>
<h2>Database Events</h2>

event_type | Meaning
-- | --
DOOR_OPENED | Reed switch detected door opening
DOOR_CLOSED | Reed switch detected door closing
DOOR_ENABLED | User enabled door monitoring from dashboard
DOOR_DISABLED | User disabled door monitoring from dashboard


<p>Software pull-up is enabled: <code>GPIO.setup(PIN_REED_SWITCH, GPIO.IN, pull_up_down=GPIO.PUD_UP)</code></p></body></html><!--EndFragment-->
</body>
</html>