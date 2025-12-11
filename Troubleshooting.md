# Troubleshooting

Common issues and their solutions.

---

## 🔌 Connection Issues

### WebSocket Connection Failed

**Symptoms:**
- "Connection failed" error in UI
- Browser console shows WebSocket errors

**Solutions:**

1. **Check server is running:**
   ```bash
   docker-compose ps
   curl http://localhost:3001/health
   ```

2. **Check port availability:**
   ```bash
   netstat -tlnp | grep 3001
   ```

3. **Check firewall:**
   ```bash
   sudo ufw status
   sudo ufw allow 3001
   ```

4. **Check client configuration:**
   ```javascript
   // client/js/config.js
   WS_URL: 'ws://localhost:3001/ws'  // Development
   WS_URL: 'wss://yourdomain.com/ws'  // Production
   ```

5. **For production, check nginx proxy:**
   ```nginx
   location /ws {
       proxy_pass http://127.0.0.1:3001;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
   }
   ```

### Connection Drops Frequently

**Symptoms:**
- Disconnects every few seconds/minutes
- "Reconnecting..." message appears often

**Solutions:**

1. **Check keepalive settings:**
   ```javascript
   // Ensure ping/pong is working
   PING_INTERVAL: 30000  // 30 seconds
   ```

2. **Increase nginx timeout:**
   ```nginx
   proxy_read_timeout 86400;
   proxy_send_timeout 86400;
   ```

3. **Check for proxy timeouts** (Cloudflare, load balancers):
   - Cloudflare: Enable WebSocket support
   - AWS ALB: Increase idle timeout

---

## 📱 Telegram Issues

### Webhook Not Receiving Messages

**Symptoms:**
- Messages sent but not delivered
- No webhook calls in server logs

**Solutions:**

1. **Verify webhook is set:**
   ```bash
   curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
   ```

2. **Check URL is correct and HTTPS:**
   ```bash
   curl -X POST "https://api.telegram.org/bot<TOKEN>/setWebhook" \
     -d "url=https://yourdomain.com/webhook/telegram"
   ```

3. **Check certificate is valid:**
   ```bash
   curl -I https://yourdomain.com/webhook/telegram
   ```

4. **Check secret token matches:**
   ```bash
   # In .env
   TELEGRAM_WEBHOOK_SECRET=your_secret
   
   # When setting webhook
   curl -X POST "https://api.telegram.org/bot<TOKEN>/setWebhook" \
     -d "url=https://..." \
     -d "secret_token=your_secret"
   ```

5. **Check server logs for incoming requests:**
   ```bash
   docker-compose logs -f server | grep webhook
   ```

### Bot Not Seeing Messages in Group

**Symptoms:**
- Bot is in group but doesn't receive messages
- Works in private chat but not groups

**Solutions:**

1. **Disable privacy mode:**
   - Message @BotFather
   - Send `/setprivacy`
   - Select your bot
   - Click "Disable"

2. **Or make bot an admin:**
   - Open group settings
   - Go to Administrators
   - Add bot as admin
   - No special permissions needed

### "Unauthorized" Error

**Symptoms:**
- 401 error when calling Telegram API
- "Unauthorized" in logs

**Solutions:**

1. **Verify bot token:**
   ```bash
   curl "https://api.telegram.org/bot<TOKEN>/getMe"
   ```

2. **Check for typos in `.env`:**
   ```bash
   TELEGRAM_BOT_TOKEN=123456789:ABCdef...  # No quotes!
   ```

3. **Regenerate token if compromised:**
   - Message @BotFather
   - Send `/revoke`
   - Select bot
   - Get new token

---

## 🗄️ Redis Issues

### Cannot Connect to Redis

**Symptoms:**
- "Redis connection failed" error
- Server crashes on startup

**Solutions:**

1. **Check Redis is running:**
   ```bash
   docker-compose ps redis
   redis-cli ping  # Should return PONG
   ```

2. **Check connection string:**
   ```bash
   REDIS_URL=redis://localhost:6379
   # Or with Docker
   REDIS_URL=redis://redis:6379
   ```

3. **Check Redis logs:**
   ```bash
   docker-compose logs redis
   ```

4. **Test connection manually:**
   ```bash
   redis-cli -h localhost -p 6379
   > PING
   ```

### Redis Memory Full

**Symptoms:**
- "OOM command not allowed" errors
- Server operations fail

**Solutions:**

1. **Check memory usage:**
   ```bash
   redis-cli INFO memory
   ```

2. **Set memory limit and policy:**
   ```yaml
   # docker-compose.yml
   redis:
     command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
   ```

3. **Clear old keys (development only):**
   ```bash
   redis-cli FLUSHALL
   ```

---

## 🌍 Translation Issues

### LibreTranslate Not Starting

**Symptoms:**
- Container exits immediately
- Translation feature unavailable

**Solutions:**

1. **Check logs:**
   ```bash
   docker-compose logs libretranslate
   ```

2. **Wait for model download** (first run takes 5-10 minutes):
   ```bash
   docker-compose logs -f libretranslate
   # Look for "Running on http://0.0.0.0:5000"
   ```

3. **Check available memory** (needs ~2GB for default languages):
   ```bash
   free -h
   ```

4. **Reduce languages to save memory:**
   ```yaml
   libretranslate:
     environment:
       - LT_LOAD_ONLY=en,es,fr,de
   ```

### Translation Returns Errors

**Symptoms:**
- "Translation failed" in UI
- HTTP 500 from LibreTranslate

**Solutions:**

1. **Check LibreTranslate is healthy:**
   ```bash
   curl http://localhost:5000/languages
   ```

2. **Test translation directly:**
   ```bash
   curl -X POST http://localhost:5000/translate \
     -H "Content-Type: application/json" \
     -d '{"q":"Hello","source":"en","target":"es"}'
   ```

3. **Check language is supported:**
   ```bash
   curl http://localhost:5000/languages | jq '.[] | .code'
   ```

### Translation is Slow

**Solutions:**

1. **Use GPU acceleration** (if available):
   ```yaml
   libretranslate:
     deploy:
       resources:
         reservations:
           devices:
             - capabilities: [gpu]
   ```

2. **Increase container resources:**
   ```yaml
   libretranslate:
     deploy:
       resources:
         limits:
           cpus: '2'
           memory: 4G
   ```

3. **Run multiple instances** behind load balancer

---

## 🖥️ Client Issues

### "Room Not Found" Error

**Symptoms:**
- Cannot join room
- Error when entering room ID

**Solutions:**

1. **Check room ID is correct** (case-sensitive)

2. **Check room hasn't expired:**
   - Rooms are cleaned up after all users leave
   - Default timeout: 5 minutes

3. **Verify server has room registered:**
   ```bash
   redis-cli KEYS "room:*"
   ```

### Messages Not Appearing

**Symptoms:**
- Message sent but doesn't appear for others
- No errors shown

**Solutions:**

1. **Check WebSocket connection** (browser console)

2. **Check Redis pub/sub is working:**
   ```bash
   # Terminal 1
   redis-cli SUBSCRIBE "room:METEOR-1234"
   
   # Terminal 2
   redis-cli PUBLISH "room:METEOR-1234" "test"
   ```

3. **Check Telegram message was sent:**
   ```bash
   docker-compose logs server | grep telegram
   ```

4. **Verify webhook is receiving:**
   ```bash
   docker-compose logs server | grep webhook
   ```

### Encryption/Decryption Errors

**Symptoms:**
- "Decryption failed" error
- Garbled text displayed

**Solutions:**

1. **Verify both users have same key** (copy-paste errors are common)

2. **Check for browser compatibility:**
   - Web Crypto API requires modern browser
   - Must be HTTPS (or localhost)

3. **Clear browser cache and rejoin**

4. **Check key format:**
   - Should be base64 encoded
   - No spaces or special characters

---

## 🐳 Docker Issues

### Container Won't Start

**Solutions:**

1. **Check logs:**
   ```bash
   docker-compose logs <service>
   ```

2. **Rebuild images:**
   ```bash
   docker-compose build --no-cache
   ```

3. **Check port conflicts:**
   ```bash
   netstat -tlnp | grep -E '3000|3001|5000|6379'
   ```

4. **Reset Docker state:**
   ```bash
   docker-compose down -v
   docker-compose up
   ```

### Permission Denied Errors

**Solutions:**

1. **Fix volume permissions:**
   ```bash
   sudo chown -R $USER:$USER ./data
   ```

2. **Run without sudo** (add user to docker group):
   ```bash
   sudo usermod -aG docker $USER
   # Log out and back in
   ```

---

## 📊 Performance Issues

### High CPU Usage

**Solutions:**

1. **Check for runaway processes:**
   ```bash
   docker stats
   ```

2. **Enable production mode:**
   ```bash
   NODE_ENV=production
   ```

3. **Add rate limiting:**
   ```bash
   RATE_LIMIT_MAX_REQUESTS=50
   ```

### High Memory Usage

**Solutions:**

1. **Limit LibreTranslate languages:**
   ```yaml
   - LT_LOAD_ONLY=en,es,fr
   ```

2. **Set Redis memory limit:**
   ```yaml
   command: redis-server --maxmemory 128mb
   ```

3. **Set Node.js memory limit:**
   ```yaml
   server:
     environment:
       - NODE_OPTIONS=--max-old-space-size=512
   ```

---

## 🔍 Debugging

### Enable Debug Logging

```bash
# .env
LOG_LEVEL=debug
DEBUG_MODE=true
```

### View All Logs

```bash
docker-compose logs -f
```

### Test Individual Components

```bash
# Redis
redis-cli ping

# LibreTranslate
curl http://localhost:5000/languages

# Server health
curl http://localhost:3001/health

# Telegram bot
curl "https://api.telegram.org/bot<TOKEN>/getMe"
```

### Browser Console

Open Developer Tools (F12) and check:
- Console for JavaScript errors
- Network tab for failed requests
- WebSocket frames

---

## 🆘 Getting Help

If you can't solve your issue:

1. **Search existing issues** on GitHub
2. **Check logs** thoroughly
3. **Open an issue** with:
   - Description of problem
   - Steps to reproduce
   - Relevant logs
   - Environment details (OS, Docker version, browser)

---

## 📚 Next Steps

- [[Configuration]] — Check your settings
- [[Security]] — Security-related issues
- [[Installation]] — Reinstall if needed