<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1>
<p>Complete reference for all Enclawe configuration options.</p>
<hr>
<h2>📁 Configuration Files</h2>

File | Purpose
-- | --
.env | Environment variables (secrets, URLs)
docker-compose.yml | Docker service configuration
client/js/config.js | Client-side configuration


<hr>
<h2>🖥️ Client Configuration</h2>
<p>Edit <code>client/js/config.js</code>:</p>
<pre><code class="language-javascript">const CONFIG = {
  // WebSocket server URL
  WS_URL: 'wss://enclawe.example.com/ws',
  
  // For development
  // WS_URL: 'ws://localhost:3001/ws',
  
  // Translation service
  TRANSLATE_URL: 'https://enclawe.example.com/translate',
  // Or direct to LibreTranslate:
  // TRANSLATE_URL: 'http://localhost:5000',
  
  // Enable/disable translation
  TRANSLATE_ENABLED: true,
  
  // Default language
  DEFAULT_LANGUAGE: 'en',
  
  // Available languages
  LANGUAGES: [
    { code: 'en', name: 'English', flag: '🇬🇧' },
    { code: 'es', name: 'Español', flag: '🇪🇸' },
    { code: 'fr', name: 'Français', flag: '🇫🇷' },
    { code: 'de', name: 'Deutsch', flag: '🇩🇪' },
    { code: 'it', name: 'Italiano', flag: '🇮🇹' },
    { code: 'pt', name: 'Português', flag: '🇵🇹' },
    { code: 'zh', name: '中文', flag: '🇨🇳' },
    { code: 'ja', name: '日本語', flag: '🇯🇵' },
    { code: 'ko', name: '한국어', flag: '🇰🇷' },
    { code: 'ar', name: 'العربية', flag: '🇸🇦' },
    { code: 'ru', name: 'Русский', flag: '🇷🇺' },
    { code: 'da', name: 'Dansk', flag: '🇩🇰' },
    { code: 'nl', name: 'Nederlands', flag: '🇳🇱' },
    { code: 'pl', name: 'Polski', flag: '🇵🇱' }
  ],
  
  // UI settings
  MAX_MESSAGE_DISPLAY: 100,  // Max messages in chat window
  RECONNECT_INTERVAL: 3000,  // WebSocket reconnect delay (ms)
  PING_INTERVAL: 30000       // Keepalive ping interval (ms)
};
</code></pre>
<hr>
<h2>🐳 Docker Compose Configuration</h2>
<h3>Development (default)</h3>
<pre><code class="language-yaml"># docker-compose.yml is configured for development
docker-compose up
</code></pre>
<h3>Production</h3>
<p>Create <code>docker-compose.prod.yml</code>:</p>
<pre><code class="language-yaml">version: '3.8'

services:
  client:
    restart: always
    
  server:
    restart: always
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=warn
      - LOG_FORMAT=json
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1'
          memory: 512M
          
  redis:
    restart: always
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    
  libretranslate:
    restart: always
    environment:
      - LT_FRONTEND=false  # Disable web UI
</code></pre>
<p>Run with:</p>
<pre><code class="language-bash">docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
</code></pre>
<hr>
<h2>🌐 LibreTranslate Configuration</h2>
<h3>Limit Languages (Reduce Memory)</h3>
<pre><code class="language-yaml">libretranslate:
  environment:
    - LT_LOAD_ONLY=en,es,fr,de,it
</code></pre>
<h3>Disable Web Interface</h3>
<pre><code class="language-yaml">libretranslate:
  environment:
    - LT_FRONTEND=false
</code></pre>
<h3>Require API Key</h3>
<pre><code class="language-yaml">libretranslate:
  environment:
    - LT_API_KEYS=true
  command: --api-keys
</code></pre>
<p>Then generate keys:</p>
<pre><code class="language-bash">docker-compose exec libretranslate ltmanage keys add --name enclawe --req-limit 100
</code></pre>
<h3>Full Options</h3>
<p>See <a href="https://github.com/LibreTranslate/LibreTranslate#configuration">LibreTranslate documentation</a>.</p>
<hr>
<h2>🔒 Security Hardening</h2>
<h3>Production Checklist</h3>
<pre><code class="language-bash"># .env for production

NODE_ENV=production
LOG_LEVEL=warn
LOG_FORMAT=json

# Restrict CORS
CORS_ORIGINS=https://enclawe.yourdomain.com

# Strong rate limits
RATE_LIMIT_MAX_REQUESTS=50
RATE_LIMIT_JOIN_MAX=5
RATE_LIMIT_CREATE_MAX=2

# Secure webhook secret (generate random)
TELEGRAM_WEBHOOK_SECRET=$(openssl rand -hex 32)

# Short message lifetime
MESSAGE_ACK_TIMEOUT_MS=15000
ROOM_CLEANUP_TIMEOUT_MS=60000
</code></pre>
<h3>Redis Security</h3>
<p>If Redis is exposed:</p>
<pre><code class="language-bash">REDIS_URL=redis://:strong_password_here@redis:6379
</code></pre>
<p>In <code>docker-compose.yml</code>:</p>
<pre><code class="language-yaml">redis:
  command: redis-server --requirepass strong_password_here
</code></pre>
<hr>
<h2>📊 Example Configurations</h2>
<h3>Minimal (Local Development)</h3>
<pre><code class="language-bash"># .env
NODE_ENV=development
SKIP_TELEGRAM=true
TRANSLATE_ENABLED=false
</code></pre>
<h3>Standard (With Telegram)</h3>
<pre><code class="language-bash"># .env
NODE_ENV=development
TELEGRAM_BOT_TOKEN=123456789:ABC...
TELEGRAM_WEBHOOK_URL=https://your-ngrok-url.ngrok.io/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=dev_secret_123
TRANSLATE_ENABLED=true
TRANSLATE_URL=http://localhost:5000
</code></pre>
<h3>Production (Full)</h3>
<pre><code class="language-bash"># .env
NODE_ENV=production
PORT=3001
HOST=0.0.0.0

REDIS_URL=redis://:secretpassword@redis:6379

TELEGRAM_BOT_TOKEN=123456789:ABC...
TELEGRAM_WEBHOOK_URL=https://enclawe.example.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=a1b2c3d4e5f6...

TRANSLATE_URL=http://libretranslate:5000
TRANSLATE_ENABLED=true

RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=50

LOG_LEVEL=warn
LOG_FORMAT=json

CORS_ORIGINS=https://enclawe.example.com
</code></pre>
<hr>
<h2>📚 Next Steps</h2>
<ul>
<li>[[Installation]] — Setup guide</li>
<li>[[Telegram Setup]] — Detailed bot configuration</li>
<li>[[Security]] — Security best practices</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Configuration

Complete reference for all Enclawe configuration options.

---

## 📁 Configuration Files

| File | Purpose |
|------|---------|
| `.env` | Environment variables (secrets, URLs) |
| `docker-compose.yml` | Docker service configuration |
| `client/js/config.js` | Client-side configuration |

---

## 🔧 Environment Variables

### Server Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `NODE_ENV` | `development` | Environment: `development`, `production`, `test` |
| `PORT` | `3001` | Server port |
| `HOST` | `0.0.0.0` | Server bind address |

### Redis

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_URL` | `redis://localhost:6379` | Redis connection string |
| `REDIS_PASSWORD` | — | Redis password (if required) |

**Redis URL Format:**
```
redis://[[username:]password@]host[:port][/database]
```

Examples:
```bash
REDIS_URL=redis://localhost:6379
REDIS_URL=redis://:mypassword@redis.example.com:6379/0
REDIS_URL=rediss://user:pass@redis.example.com:6380  # TLS
```

### Telegram Bot

| Variable | Required | Description |
|----------|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | ✅ | Bot token from @BotFather |
| `TELEGRAM_WEBHOOK_URL` | ✅* | Public HTTPS URL for webhooks |
| `TELEGRAM_WEBHOOK_SECRET` | ✅* | Secret to verify webhook requests |
| `TELEGRAM_CHAT_ID` | — | Pre-configured relay group ID |

*Required for production. Not needed if `SKIP_TELEGRAM=true`.

**Getting the Chat ID:**

1. Create a Telegram group
2. Add your bot to the group
3. Make the bot an admin
4. Send a message in the group
5. Call: `https://api.telegram.org/bot<TOKEN>/getUpdates`
6. Find `"chat":{"id":-1001234567890}` in the response

### Translation

| Variable | Default | Description |
|----------|---------|-------------|
| `TRANSLATE_URL` | `http://localhost:5000` | LibreTranslate instance URL |
| `TRANSLATE_ENABLED` | `true` | Enable/disable translation |

**Public LibreTranslate Instances** (not recommended for production):
- `https://libretranslate.com` (rate limited)
- `https://translate.argosopentech.com`

For production, self-host LibreTranslate.

### Rate Limiting

| Variable | Default | Description |
|----------|---------|-------------|
| `RATE_LIMIT_WINDOW_MS` | `60000` | Time window in milliseconds |
| `RATE_LIMIT_MAX_REQUESTS` | `100` | Max requests per window |
| `RATE_LIMIT_JOIN_MAX` | `10` | Max room joins per window |
| `RATE_LIMIT_JOIN_WINDOW_MS` | `60000` | Join rate limit window |
| `RATE_LIMIT_CREATE_MAX` | `5` | Max room creations per window |
| `RATE_LIMIT_CREATE_WINDOW_MS` | `3600000` | Create rate limit window (1 hour) |

### Message Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `MAX_MESSAGE_LENGTH` | `4096` | Maximum message length (chars) |
| `MESSAGE_ACK_TIMEOUT_MS` | `30000` | Delete message after timeout |
| `ROOM_CLEANUP_TIMEOUT_MS` | `300000` | Clean up room after last user leaves |

### Logging

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` | Log level: `error`, `warn`, `info`, `debug` |
| `LOG_FORMAT` | `pretty` | Log format: `json`, `pretty` |

### Security

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS_ORIGINS` | `*` | Allowed CORS origins (comma-separated) |

Example:
```bash
CORS_ORIGINS=https://enclawe.example.com,https://www.enclawe.example.com
```

### Development Only

| Variable | Default | Description |
|----------|---------|-------------|
| `DEBUG_MODE` | `false` | Extra logging, disable rate limits |
| `SKIP_TELEGRAM` | `false` | Skip Telegram integration (local testing) |

---

## 🖥️ Client Configuration

Edit `client/js/config.js`:

```javascript
const CONFIG = {
  // WebSocket server URL
  WS_URL: 'wss://enclawe.example.com/ws',
  
  // For development
  // WS_URL: 'ws://localhost:3001/ws',
  
  // Translation service
  TRANSLATE_URL: 'https://enclawe.example.com/translate',
  // Or direct to LibreTranslate:
  // TRANSLATE_URL: 'http://localhost:5000',
  
  // Enable/disable translation
  TRANSLATE_ENABLED: true,
  
  // Default language
  DEFAULT_LANGUAGE: 'en',
  
  // Available languages
  LANGUAGES: [
    { code: 'en', name: 'English', flag: '🇬🇧' },
    { code: 'es', name: 'Español', flag: '🇪🇸' },
    { code: 'fr', name: 'Français', flag: '🇫🇷' },
    { code: 'de', name: 'Deutsch', flag: '🇩🇪' },
    { code: 'it', name: 'Italiano', flag: '🇮🇹' },
    { code: 'pt', name: 'Português', flag: '🇵🇹' },
    { code: 'zh', name: '中文', flag: '🇨🇳' },
    { code: 'ja', name: '日本語', flag: '🇯🇵' },
    { code: 'ko', name: '한국어', flag: '🇰🇷' },
    { code: 'ar', name: 'العربية', flag: '🇸🇦' },
    { code: 'ru', name: 'Русский', flag: '🇷🇺' },
    { code: 'da', name: 'Dansk', flag: '🇩🇰' },
    { code: 'nl', name: 'Nederlands', flag: '🇳🇱' },
    { code: 'pl', name: 'Polski', flag: '🇵🇱' }
  ],
  
  // UI settings
  MAX_MESSAGE_DISPLAY: 100,  // Max messages in chat window
  RECONNECT_INTERVAL: 3000,  // WebSocket reconnect delay (ms)
  PING_INTERVAL: 30000       // Keepalive ping interval (ms)
};
```

---

## 🐳 Docker Compose Configuration

### Development (default)

```yaml
# docker-compose.yml is configured for development
docker-compose up
```

### Production

Create `docker-compose.prod.yml`:

```yaml
version: '3.8'

services:
  client:
    restart: always
    
  server:
    restart: always
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=warn
      - LOG_FORMAT=json
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1'
          memory: 512M
          
  redis:
    restart: always
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    
  libretranslate:
    restart: always
    environment:
      - LT_FRONTEND=false  # Disable web UI
```

Run with:
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## 🌐 LibreTranslate Configuration

### Limit Languages (Reduce Memory)

```yaml
libretranslate:
  environment:
    - LT_LOAD_ONLY=en,es,fr,de,it
```

### Disable Web Interface

```yaml
libretranslate:
  environment:
    - LT_FRONTEND=false
```

### Require API Key

```yaml
libretranslate:
  environment:
    - LT_API_KEYS=true
  command: --api-keys
```

Then generate keys:
```bash
docker-compose exec libretranslate ltmanage keys add --name enclawe --req-limit 100
```

### Full Options

See [[LibreTranslate documentation](https://github.com/LibreTranslate/LibreTranslate#configuration)](https://github.com/LibreTranslate/LibreTranslate#configuration).

---

## 🔒 Security Hardening

### Production Checklist

```bash
# .env for production

NODE_ENV=production
LOG_LEVEL=warn
LOG_FORMAT=json

# Restrict CORS
CORS_ORIGINS=https://enclawe.yourdomain.com

# Strong rate limits
RATE_LIMIT_MAX_REQUESTS=50
RATE_LIMIT_JOIN_MAX=5
RATE_LIMIT_CREATE_MAX=2

# Secure webhook secret (generate random)
TELEGRAM_WEBHOOK_SECRET=$(openssl rand -hex 32)

# Short message lifetime
MESSAGE_ACK_TIMEOUT_MS=15000
ROOM_CLEANUP_TIMEOUT_MS=60000
```

### Redis Security

If Redis is exposed:
```bash
REDIS_URL=redis://:strong_password_here@redis:6379
```

In `docker-compose.yml`:
```yaml
redis:
  command: redis-server --requirepass strong_password_here
```

---

## 📊 Example Configurations

### Minimal (Local Development)

```bash
# .env
NODE_ENV=development
SKIP_TELEGRAM=true
TRANSLATE_ENABLED=false
```

### Standard (With Telegram)

```bash
# .env
NODE_ENV=development
TELEGRAM_BOT_TOKEN=123456789:ABC...
TELEGRAM_WEBHOOK_URL=https://your-ngrok-url.ngrok.io/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=dev_secret_123
TRANSLATE_ENABLED=true
TRANSLATE_URL=http://localhost:5000
```

### Production (Full)

```bash
# .env
NODE_ENV=production
PORT=3001
HOST=0.0.0.0

REDIS_URL=redis://:secretpassword@redis:6379

TELEGRAM_BOT_TOKEN=123456789:ABC...
TELEGRAM_WEBHOOK_URL=https://enclawe.example.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=a1b2c3d4e5f6...

TRANSLATE_URL=http://libretranslate:5000
TRANSLATE_ENABLED=true

RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=50

LOG_LEVEL=warn
LOG_FORMAT=json

CORS_ORIGINS=https://enclawe.example.com
```

---

## 📚 Next Steps

- [[Installation]] — Setup guide
- [[Telegram Setup]] — Detailed bot configuration
- [[Security]] — Security best practices