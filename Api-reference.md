<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>Complete API documentation for Enclawe.</p>
<hr>
<h2>📡 WebSocket Protocol</h2>
<h3>Connection</h3>
<p><strong>Endpoint:</strong> <code>wss://yourdomain.com/ws</code> (or <code>ws://localhost:3001/ws</code> for development)</p>
<p><strong>Protocol:</strong> WebSocket with JSON messages</p>
<h3>Message Format</h3>
<p>All messages are JSON objects with a <code>type</code> field:</p>
<pre><code class="language-typescript">interface Message {
  type: string;
  [key: string]: any;
}
</code></pre>
<hr>
<h2>📤 Client → Server Messages</h2>
<h3><code>join</code> - Join a Room</h3>
<p>Join an existing room or implicitly create one.</p>
<pre><code class="language-json">{
  "type": "join",
  "room": "METEOR-7291",
  "identity": "🔵 Blue Fox",
  "lang": "en"
}
</code></pre>

Field | Type | Required | Description
-- | -- | -- | --
type | string | ✅ | Must be "join"
room | string | ✅ | Room ID (e.g., "METEOR-7291")
identity | string | ✅ | User identity (e.g., "🔵 Blue Fox")
lang | string | ✅ | ISO language code (e.g., "en", "da")


<p>Full list depends on LibreTranslate configuration.</p>
<hr>
<h2>🆔 ID Formats</h2>
<h3>Room ID</h3>
<p><strong>Format:</strong> <code>WORD-NNNN</code></p>
<p><strong>Example:</strong> <code>METEOR-7291</code></p>
<p><strong>Generation:</strong></p>
<pre><code class="language-javascript">const WORDS = ['METEOR', 'AURORA', 'NEBULA', ...];
const word = WORDS[Math.floor(Math.random() * WORDS.length)];
const number = String(Math.floor(Math.random() * 10000)).padStart(4, '0');
const roomId = `${word}-${number}`;
</code></pre>
<h3>Message ID</h3>
<p><strong>Format:</strong> <code>msg_XXXXXXXXXXXX</code></p>
<p><strong>Example:</strong> <code>msg_a1b2c3d4e5f6</code></p>
<p><strong>Generation:</strong> Random alphanumeric, 12 characters</p>
<h3>User Identity</h3>
<p><strong>Format:</strong> <code>{emoji} {Color} {Animal}</code></p>
<p><strong>Example:</strong> <code>🔵 Blue Fox</code></p>
<hr>
<h2>📚 Next Steps</h2>
<ul>
<li>[[How It Works]] — Flow diagrams</li>
<li>[[Security]] — Encryption details</li>
<li>[[Configuration]] — Setup options</li>
</ul></body></html><!--EndFragment-->
</body>
</html>