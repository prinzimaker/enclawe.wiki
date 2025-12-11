<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1>
<p>This guide covers how to set up your own Enclawe instance.</p>
<hr>
<h2>📋 Prerequisites</h2>
<p>Before you begin, ensure you have:</p>

Requirement | Version | Notes
-- | -- | --
Docker | 20.10+ | Install Docker
Docker Compose | 2.0+ | Usually bundled with Docker Desktop
Telegram Account | — | To create a bot
Domain + HTTPS | — | Required for Telegram webhooks (production)


<p>For development without webhooks, you can use polling mode (see [[Configuration]]).</p>
<hr>
<h2>🚀 Quick Start (Docker)</h2>
<h3>Step 1: Clone the Repository</h3>
<pre><code class="language-bash">git clone https://github.com/YOUR_USERNAME/enclawe.git
cd enclawe
</code></pre>
<h3>Step 2: Create Telegram Bot</h3>
<ol>
<li>Open Telegram and message <a href="https://t.me/botfather">@BotFather</a></li>
<li>Send <code>/newbot</code></li>
<li>Follow the prompts to name your bot</li>
<li>Copy the <strong>API token</strong> (looks like <code>123456789:ABCdefGHI...</code>)</li>
<li>Send <code>/setprivacy</code> → Select your bot → Click <strong>Disable</strong></li>
</ol>
<h3>Step 3: Configure Environment</h3>
<pre><code class="language-bash"># Copy the template
cp .env.example .env

# Edit with your values
nano .env
</code></pre>
<p>Minimum required settings:</p>
<pre><code class="language-bash">TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_WEBHOOK_URL=https://your-domain.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=generate_a_random_string_here
</code></pre>
<p>For local development without webhooks:</p>
<pre><code class="language-bash">TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
SKIP_TELEGRAM=true  # Uses mock for local testing
</code></pre>
<h3>Step 4: Start Services</h3>
<pre><code class="language-bash">docker-compose up -d
</code></pre>
<p>This starts:</p>
<ul>
<li><strong>Client</strong> (web UI) on port <code>3000</code></li>
<li><strong>Server</strong> (WebSocket/API) on port <code>3001</code></li>
<li><strong>Redis</strong> on port <code>6379</code></li>
<li><strong>LibreTranslate</strong> on port <code>5000</code></li>
</ul>
<h3>Step 5: Verify</h3>
<pre><code class="language-bash"># Check all services are running
docker-compose ps

# Check logs
docker-compose logs -f server
</code></pre>
<p>Open http://localhost:3000 in your browser.</p>
<hr>
<h2>🔧 Manual Installation (Development)</h2>
<p>If you prefer to run services individually:</p>
<h3>1. Install Dependencies</h3>
<pre><code class="language-bash"># Node.js 18+ required
node --version

# Install server dependencies
cd server
npm install

# No build step for client (static files)
</code></pre>
<h3>2. Start Redis</h3>
<pre><code class="language-bash"># Using Docker
docker run -d -p 6379:6379 redis:7-alpine

# Or install locally (Ubuntu)
sudo apt install redis-server
sudo systemctl start redis
</code></pre>
<h3>3. Start LibreTranslate (Optional)</h3>
<pre><code class="language-bash">docker run -d -p 5000:5000 libretranslate/libretranslate
</code></pre>
<p>First run downloads language models (~5-10 minutes).</p>
<h3>4. Configure Environment</h3>
<pre><code class="language-bash">cd server
cp ../.env.example .env
nano .env
</code></pre>
<h3>5. Start Server</h3>
<pre><code class="language-bash"># Development mode (auto-reload)
npm run dev

# Production mode
npm start
</code></pre>
<h3>6. Serve Client</h3>
<pre><code class="language-bash">cd client

# Using Python
python -m http.server 3000

# Using Node
npx serve -l 3000

# Using PHP
php -S localhost:3000
</code></pre>
<hr>
<h2>🌐 Production Deployment</h2>
<h3>Requirements</h3>
<ul>
<li><strong>HTTPS</strong>: Required for Telegram webhooks and WebSocket security</li>
<li><strong>Domain</strong>: Point your domain to your server</li>
<li><strong>Reverse Proxy</strong>: nginx or Traefik recommended</li>
</ul>
<h3>Nginx Configuration</h3>
<pre><code class="language-nginx"># /etc/nginx/sites-available/enclawe

upstream enclawe_server {
    server 127.0.0.1:3001;
}

server {
    listen 443 ssl http2;
    server_name enclawe.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/enclawe.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/enclawe.yourdomain.com/privkey.pem;

    # Static files (client)
    location / {
        root /var/www/enclawe/client;
        try_files $uri $uri/ /index.html;
    }

    # WebSocket endpoint
    location /ws {
        proxy_pass http://enclawe_server;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400;
    }

    # Telegram webhook
    location /webhook/telegram {
        proxy_pass http://enclawe_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Health check
    location /health {
        proxy_pass http://enclawe_server;
    }
}

server {
    listen 80;
    server_name enclawe.yourdomain.com;
    return 301 https://$server_name$request_uri;
}
</code></pre>
<h3>Set Up Telegram Webhook</h3>
<p>After your server is running with HTTPS:</p>
<pre><code class="language-bash">curl -X POST "https://api.telegram.org/bot&lt;YOUR_TOKEN&gt;/setWebhook" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://enclawe.yourdomain.com/webhook/telegram",
    "secret_token": "your_webhook_secret"
  }'
</code></pre>
<p>Verify:</p>
<pre><code class="language-bash">curl "https://api.telegram.org/bot&lt;YOUR_TOKEN&gt;/getWebhookInfo"
</code></pre>
<hr>
<h2>☸️ Kubernetes Deployment</h2>
<p>For large-scale deployment, use the provided Kubernetes manifests:</p>
<pre><code class="language-bash">cd k8s

# Create namespace
kubectl apply -f namespace.yaml

# Create secrets (edit first!)
kubectl apply -f secret.yaml

# Deploy
kubectl apply -f .
</code></pre>
<p>See <code>k8s/</code> directory for:</p>
<ul>
<li><code>deployment-server.yaml</code> — Node.js pods with HPA</li>
<li><code>deployment-client.yaml</code> — Nginx pods for static files</li>
<li><code>service.yaml</code> — ClusterIP services</li>
<li><code>ingress.yaml</code> — Ingress with TLS</li>
<li><code>hpa.yaml</code> — Horizontal Pod Autoscaler</li>
</ul>
<hr>
<h2>🧪 Verify Installation</h2>
<h3>1. Health Check</h3>
<pre><code class="language-bash">curl http://localhost:3001/health
# Should return: {"status":"ok"}
</code></pre>
<h3>2. Redis Connection</h3>
<pre><code class="language-bash">docker-compose exec redis redis-cli ping
# Should return: PONG
</code></pre>
<h3>3. LibreTranslate</h3>
<pre><code class="language-bash">curl -X POST http://localhost:5000/translate \
  -H "Content-Type: application/json" \
  -d '{"q":"Hello","source":"en","target":"es"}'
# Should return: {"translatedText":"Hola"}
</code></pre>
<h3>4. Full Flow Test</h3>
<ol>
<li>Open http://localhost:3000</li>
<li>Create a room</li>
<li>Open another browser/incognito</li>
<li>Join with the room ID and key</li>
<li>Send a message</li>
<li>Verify it appears on both sides</li>
</ol>
<hr>
<h2>🐛 Common Issues</h2>
<h3>LibreTranslate Takes Forever to Start</h3>
<p>First run downloads language models. Wait 5-10 minutes. Check logs:</p>
<pre><code class="language-bash">docker-compose logs -f libretranslate
</code></pre>
<h3>WebSocket Connection Failed</h3>
<ul>
<li>Check server is running on port 3001</li>
<li>Check firewall rules</li>
<li>In production, ensure nginx is proxying <code>/ws</code> correctly</li>
</ul>
<h3>Telegram Webhook Not Working</h3>
<ul>
<li>Must be HTTPS with valid certificate</li>
<li>Check webhook is set: <code>curl https://api.telegram.org/bot&lt;TOKEN&gt;/getWebhookInfo</code></li>
<li>Check server logs for incoming requests</li>
</ul>
<p>See [[Troubleshooting]] for more solutions.</p>
<hr>
<h2>📚 Next Steps</h2>
<ul>
<li>[[Configuration]] — All environment variables explained</li>
<li>[[Telegram Setup]] — Detailed bot configuration</li>
<li>[[Security]] — Hardening your instance</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Installation

This guide covers how to set up your own Enclawe instance.

---

## 📋 Prerequisites

Before you begin, ensure you have:

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Docker** | 20.10+ | [[Install Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/) |
| **Docker Compose** | 2.0+ | Usually bundled with Docker Desktop |
| **Telegram Account** | — | To create a bot |
| **Domain + HTTPS** | — | Required for Telegram webhooks (production) |

For development without webhooks, you can use polling mode (see [[Configuration]]).

---

## 🚀 Quick Start (Docker)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/enclawe.git
cd enclawe
```

### Step 2: Create Telegram Bot

1. Open Telegram and message [[@BotFather](https://t.me/botfather)](https://t.me/botfather)
2. Send `/newbot`
3. Follow the prompts to name your bot
4. Copy the **API token** (looks like `123456789:ABCdefGHI...`)
5. Send `/setprivacy` → Select your bot → Click **Disable**

### Step 3: Configure Environment

```bash
# Copy the template
cp .env.example .env

# Edit with your values
nano .env
```

Minimum required settings:

```bash
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_WEBHOOK_URL=https://your-domain.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=generate_a_random_string_here
```

For local development without webhooks:

```bash
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
SKIP_TELEGRAM=true  # Uses mock for local testing
```

### Step 4: Start Services

```bash
docker-compose up -d
```

This starts:
- **Client** (web UI) on port `3000`
- **Server** (WebSocket/API) on port `3001`
- **Redis** on port `6379`
- **LibreTranslate** on port `5000`

### Step 5: Verify

```bash
# Check all services are running
docker-compose ps

# Check logs
docker-compose logs -f server
```

Open http://localhost:3000 in your browser.

---

## 🔧 Manual Installation (Development)

If you prefer to run services individually:

### 1. Install Dependencies

```bash
# Node.js 18+ required
node --version

# Install server dependencies
cd server
npm install

# No build step for client (static files)
```

### 2. Start Redis

```bash
# Using Docker
docker run -d -p 6379:6379 redis:7-alpine

# Or install locally (Ubuntu)
sudo apt install redis-server
sudo systemctl start redis
```

### 3. Start LibreTranslate (Optional)

```bash
docker run -d -p 5000:5000 libretranslate/libretranslate
```

First run downloads language models (~5-10 minutes).

### 4. Configure Environment

```bash
cd server
cp ../.env.example .env
nano .env
```

### 5. Start Server

```bash
# Development mode (auto-reload)
npm run dev

# Production mode
npm start
```

### 6. Serve Client

```bash
cd client

# Using Python
python -m http.server 3000

# Using Node
npx serve -l 3000

# Using PHP
php -S localhost:3000
```

---

## 🌐 Production Deployment

### Requirements

- **HTTPS**: Required for Telegram webhooks and WebSocket security
- **Domain**: Point your domain to your server
- **Reverse Proxy**: nginx or Traefik recommended

### Nginx Configuration

```nginx
# /etc/nginx/sites-available/enclawe

upstream enclawe_server {
    server 127.0.0.1:3001;
}

server {
    listen 443 ssl http2;
    server_name enclawe.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/enclawe.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/enclawe.yourdomain.com/privkey.pem;

    # Static files (client)
    location / {
        root /var/www/enclawe/client;
        try_files $uri $uri/ /index.html;
    }

    # WebSocket endpoint
    location /ws {
        proxy_pass http://enclawe_server;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400;
    }

    # Telegram webhook
    location /webhook/telegram {
        proxy_pass http://enclawe_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Health check
    location /health {
        proxy_pass http://enclawe_server;
    }
}

server {
    listen 80;
    server_name enclawe.yourdomain.com;
    return 301 https://$server_name$request_uri;
}
```

### Set Up Telegram Webhook

After your server is running with HTTPS:

```bash
curl -X POST "https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://enclawe.yourdomain.com/webhook/telegram",
    "secret_token": "your_webhook_secret"
  }'
```

Verify:

```bash
curl "https://api.telegram.org/bot<YOUR_TOKEN>/getWebhookInfo"
```

---

## ☸️ Kubernetes Deployment

For large-scale deployment, use the provided Kubernetes manifests:

```bash
cd k8s

# Create namespace
kubectl apply -f namespace.yaml

# Create secrets (edit first!)
kubectl apply -f secret.yaml

# Deploy
kubectl apply -f .
```

See `k8s/` directory for:
- `deployment-server.yaml` — Node.js pods with HPA
- `deployment-client.yaml` — Nginx pods for static files
- `service.yaml` — ClusterIP services
- `ingress.yaml` — Ingress with TLS
- `hpa.yaml` — Horizontal Pod Autoscaler

---

## 🧪 Verify Installation

### 1. Health Check

```bash
curl http://localhost:3001/health
# Should return: {"status":"ok"}
```

### 2. Redis Connection

```bash
docker-compose exec redis redis-cli ping
# Should return: PONG
```

### 3. LibreTranslate

```bash
curl -X POST http://localhost:5000/translate \
  -H "Content-Type: application/json" \
  -d '{"q":"Hello","source":"en","target":"es"}'
# Should return: {"translatedText":"Hola"}
```

### 4. Full Flow Test

1. Open http://localhost:3000
2. Create a room
3. Open another browser/incognito
4. Join with the room ID and key
5. Send a message
6. Verify it appears on both sides

---

## 🐛 Common Issues

### LibreTranslate Takes Forever to Start

First run downloads language models. Wait 5-10 minutes. Check logs:

```bash
docker-compose logs -f libretranslate
```

### WebSocket Connection Failed

- Check server is running on port 3001
- Check firewall rules
- In production, ensure nginx is proxying `/ws` correctly

### Telegram Webhook Not Working

- Must be HTTPS with valid certificate
- Check webhook is set: `curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo`
- Check server logs for incoming requests

See [[Troubleshooting]] for more solutions.

---

## 📚 Next Steps

- [[Configuration]] — All environment variables explained
- [[Telegram Setup]] — Detailed bot configuration
- [[Security]] — Hardening your instance