# Telegram Setup

Detailed guide for setting up the Telegram bot for Enclawe.

---

## 📋 Overview

Enclawe uses a Telegram bot to relay encrypted messages. The bot:
- Receives encrypted messages from users
- Forwards them to a Telegram group
- Triggers webhooks when messages arrive
- Deletes messages after delivery

**Important**: The bot never sees decrypted content — only encrypted blobs.

---

## 🤖 Step 1: Create the Bot

### 1.1 Open BotFather

1. Open Telegram
2. Search for `@BotFather`
3. Start a conversation

### 1.2 Create New Bot

Send: `/newbot`

BotFather will ask:
1. **Bot name**: Choose a display name (e.g., "Enclawe Relay")
2. **Username**: Must end in `bot` (e.g., `enclawe_relay_bot`)

### 1.3 Save the Token

BotFather will respond with:
```
Done! Congratulations on your new bot. You will find it at t.me/enclawe_relay_bot.
Use this token to access the HTTP API:
123456789:ABCdefGHIjklMNOpqrsTUVwxyz
```

**Save this token!** Add it to your `.env`:
```bash
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
```

---

## 🔓 Step 2: Disable Privacy Mode

By default, bots only see:
- Direct messages
- Commands (/something)
- Mentions (@botname)

We need the bot to see **all** messages in groups.

### Option A: Disable Privacy (Recommended)

1. Message `@BotFather`
2. Send `/setprivacy`
3. Select your bot
4. Click **Disable**

BotFather responds:
```
Privacy mode is disabled for your_bot.
```

### Option B: Make Bot Admin

If you prefer to keep privacy mode enabled:
1. Add bot to group
2. Go to group settings → Administrators
3. Add your bot as admin
4. No special permissions needed

Both options let the bot see all messages.

---

## 👥 Step 3: Create Relay Group

### 3.1 Create the Group

1. In Telegram, create a new group
2. Name it (e.g., "Enclawe Relay")
3. Add your bot to the group

### 3.2 Get the Chat ID

The chat ID is needed for configuration.

**Method 1: Using getUpdates**

1. Send any message in the group
2. Open in browser:
   ```
   https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
   ```
3. Find the `chat` object:
   ```json
   "chat": {
     "id": -1001234567890,
     "title": "Enclawe Relay",
     "type": "supergroup"
   }
   ```

**Method 2: Using @userinfobot**

1. Add `@userinfobot` to your group
2. It will post the chat ID
3. Remove the bot after

### 3.3 Save the Chat ID

```bash
# .env (optional, if using single-group mode)
TELEGRAM_CHAT_ID=-1001234567890
```

---

## 🌐 Step 4: Configure Webhook

### 4.1 Requirements

- **HTTPS**: Telegram requires secure webhooks
- **Valid certificate**: Self-signed won't work
- **Public URL**: Telegram must be able to reach your server

### 4.2 Get HTTPS

**Option A: Let's Encrypt (Recommended)**
```bash
sudo apt install certbot
sudo certbot certonly --standalone -d enclawe.yourdomain.com
```

**Option B: Cloudflare (Free)**
- Add your domain to Cloudflare
- Enable "Full (strict)" SSL
- Cloudflare handles certificates

**Option C: ngrok (Development)**
```bash
ngrok http 3001
# Use the https://xxx.ngrok.io URL
```

### 4.3 Set the Webhook

```bash
curl -X POST "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://enclawe.yourdomain.com/webhook/telegram",
    "secret_token": "your_random_secret_here",
    "allowed_updates": ["message"]
  }'
```

**Parameters:**
- `url`: Your webhook endpoint (HTTPS)
- `secret_token`: Random string to verify requests
- `allowed_updates`: Only receive message updates

**Response:**
```json
{
  "ok": true,
  "result": true,
  "description": "Webhook was set"
}
```

### 4.4 Verify Webhook

```bash
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
```

**Good response:**
```json
{
  "ok": true,
  "result": {
    "url": "https://enclawe.yourdomain.com/webhook/telegram",
    "has_custom_certificate": false,
    "pending_update_count": 0
  }
}
```

**Bad signs:**
- `pending_update_count` is high (webhook failing)
- `last_error_message` present

### 4.5 Update .env

```bash
TELEGRAM_WEBHOOK_URL=https://enclawe.yourdomain.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=your_random_secret_here
```

---

## 🧪 Step 5: Test the Setup

### 5.1 Test Bot Token

```bash
curl "https://api.telegram.org/bot<TOKEN>/getMe"
```

Expected:
```json
{
  "ok": true,
  "result": {
    "id": 123456789,
    "is_bot": true,
    "first_name": "Enclawe Relay",
    "username": "enclawe_relay_bot"
  }
}
```

### 5.2 Test Sending Message

```bash
curl -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{
    "chat_id": -1001234567890,
    "text": "Test message from Enclawe"
  }'
```

Check: Message appears in your Telegram group.

### 5.3 Test Webhook Receiving

1. Send a message in the Telegram group
2. Check your server logs:
   ```bash
   docker-compose logs -f server | grep webhook
   ```
3. You should see the incoming update

### 5.4 Test Deleting Message

```bash
# First, send a message and get its ID from the response
# Then delete it:
curl -X POST "https://api.telegram.org/bot<TOKEN>/deleteMessage" \
  -H "Content-Type: application/json" \
  -d '{
    "chat_id": -1001234567890,
    "message_id": 12345
  }'
```

---

## 🔧 Bot Commands (Optional)

You can set up bot commands for user convenience:

```bash
# Message @BotFather
/setcommands

# Select your bot, then send:
help - Show help information
status - Show connection status
```

---

## ⚠️ Common Issues

### "Unauthorized" (401)

- Token is wrong or revoked
- Check for typos, extra spaces
- Regenerate token if needed

### "Bad Request: chat not found"

- Chat ID is wrong
- Bot was removed from group
- Group was deleted

### "Webhook failed"

- URL not reachable from internet
- Certificate issues
- Server not running
- Wrong port

### "Bot can't see messages"

- Privacy mode is still enabled
- Bot is not admin (if privacy enabled)
- Bot was kicked from group

### "Conflict: can't use getUpdates with webhook"

- You have a webhook set but trying to use polling
- Remove webhook: 
  ```bash
  curl "https://api.telegram.org/bot<TOKEN>/deleteWebhook"
  ```

---

## 🏗️ Architecture Options

### Single Group (Simple)

All Enclawe rooms share one Telegram group. Messages include room ID for routing.

```
Enclawe Rooms          Telegram
┌──────────┐          ┌──────────┐
│ Room A   │────┐     │          │
├──────────┤    ├────►│  Single  │
│ Room B   │────┤     │  Group   │
├──────────┤    │     │          │
│ Room C   │────┘     └──────────┘
└──────────┘
```

**Pros**: Simple, no group management
**Cons**: All traffic in one place

### Multiple Groups (Advanced)

Each Enclawe room maps to a Telegram group.

```
Enclawe Rooms          Telegram
┌──────────┐          ┌──────────┐
│ Room A   │─────────►│ Group A  │
├──────────┤          ├──────────┤
│ Room B   │─────────►│ Group B  │
├──────────┤          ├──────────┤
│ Room C   │─────────►│ Group C  │
└──────────┘          └──────────┘
```

**Pros**: Better isolation
**Cons**: Complex group management, bot must be added to each

### Pre-Created Pool

Create groups in advance, assign to rooms on-demand.

**Pros**: Balance of simplicity and isolation
**Cons**: Need to maintain pool

---

## 📚 Next Steps

- [[Configuration]] — All environment variables
- [[Troubleshooting]] — Common issues
- [[Security]] — Security considerations