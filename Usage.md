<hr><h1>Usage</h1><p>Once DoomWindow is installed, it can be used to run predictions on datasets or monitor incoming data streams.</p><h2>Basic Prediction</h2><p>Example command:</p><pre><code>doomwindow predict --input events.csv --window 30
</code></pre><p>Example output:</p><pre><code>Prediction Window: 30 days

Detected Events
- Market Spike — 0.72
- Service Outage — 0.54
- Anomaly Event — 0.33
</code></pre><h2>Monitoring Mode</h2><p>DoomWindow can also run continuously:</p><pre><code>doomwindow monitor --source api
</code></pre><p>In monitoring mode the system:</p><ul><li><p>collects new data</p></li><li><p>updates predictions</p></li><li><p>generates alerts when thresholds are reached</p></li></ul><h2>Output Formats</h2><p>Predictions can typically be exported as:</p><ul><li><p>JSON</p></li><li><p>CSV</p></li><li><p>text reports</p></li></ul><h2>License</h2><p>This project is distributed under its license terms.<br>See the <strong>LICENSE</strong> file in the repository for details.</p>