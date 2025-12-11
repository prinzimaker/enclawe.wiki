# How It Works

This page explains how Enclawe works, from creating a room to sending encrypted messages across languages.

---

## 🎯 The Big Picture

Enclawe is a chat system where:

1. **Encryption happens in your browser** — the server never sees plaintext
2. **Telegram acts as a blind relay** — it carries encrypted blobs it cannot read
3. **Translation happens locally** — each person reads in their own language
4. **Messages are ephemeral** — deleted after delivery, no history

---

## 🏠 Creating a Room

When you click "Create Room":

```
┌─────────────────────────────────────────────────────────┐
│                     YOUR BROWSER                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Generate Room ID:     "METEOR-7291"                 │
│                                                         │
│  2. Generate Encryption Key:  "a8Kx9mN2pQ..."           │
│     (256-bit random key)                                │
│                                                         │
│  3. Generate Your Identity:  "🔵 Blue Fox"              │
│     (random color + animal)                             │
│                                                         │
│  4. Connect to server via WebSocket                     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

You receive:
- **Room ID**: `METEOR-7291` — identifies the chat room
- **Key**: `a8Kx9mN2pQ...` — required to decrypt messages

**You must share BOTH with your chat partner(s)** via a secure channel (Signal, in-person, etc.)

---

## 🚪 Joining a Room

When someone joins with the Room ID + Key:

```
┌─────────────────────────────────────────────────────────┐
│                   THEIR BROWSER                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Enter Room ID:     "METEOR-7291"                    │
│                                                         │
│  2. Enter Key:         "a8Kx9mN2pQ..."                  │
│                                                         │
│  3. Select Language:    Danish 🇩🇰                       │
│                                                         │
│  4. System assigns identity:  "🟢 Green Wolf"           │
│                                                         │
│  5. Connect to server, join room                        │
│                                                         │
│  6. See: "🔵 Blue Fox is here"                          │
│     (but NO message history — ephemeral!)               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Important**: They don't see past messages. Enclawe is for real-time chat, not asynchronous messaging.

---

## 💬 Sending a Message

Here's what happens when Alice (English) sends "Hello everyone!":

### Step 1: Create Message Object

```json
{
  "sender": "🔵 Blue Fox",
  "lang": "en",
  "text": "Hello everyone!",
  "ts": 1699999999999
}
```

### Step 2: Encrypt in Browser

Using AES-256-GCM (Web Crypto API):

```
Plaintext JSON  ──►  AES-256-GCM  ──►  "U2FsdGVkX1+8J3nK9x..."
                         │
                    Room Key
```

### Step 3: Send to Server

```json
{
  "type": "message",
  "room": "METEOR-7291",
  "payload": "U2FsdGVkX1+8J3nK9x..."
}
```

The server sees `payload` but **cannot decrypt it** (doesn't have the key).

### Step 4: Relay via Telegram

Server sends to Telegram Bot API:

```json
{
  "chat_id": -1001234567890,
  "text": "{\"r\":\"METEOR-7291\",\"p\":\"U2FsdGVkX1+8J3nK9x...\"}"
}
```

**Telegram sees only encrypted gibberish.**

### Step 5: Webhook Receives

Telegram calls the webhook. Server extracts room ID, publishes to Redis.

### Step 6: Deliver to Recipients

All connected clients in room `METEOR-7291` receive the encrypted payload.

### Step 7: Decrypt in Recipient's Browser

Bob's browser:
```
"U2FsdGVkX1+8J3nK9x..."  ──►  AES-256-GCM  ──►  Original JSON
                                    │
                               Room Key
```

### Step 8: Translate

Bob's language is Danish. His browser:

```
"Hello everyone!"  ──►  LibreTranslate (en→da)  ──►  "Hej alle sammen!"
```

### Step 9: Display

Bob sees:
```
🔵 Blue Fox: Hej alle sammen!
```

### Step 10: ACK and Delete

1. Bob's browser sends ACK to server
2. Server confirms all recipients received
3. Server calls Telegram: `deleteMessage`
4. Message no longer exists anywhere

---

## 🔄 The Complete Flow (Diagram)

```
Alice (EN)                    Server                 Telegram                    Bob (DA)
    │                           │                       │                          │
    │ 1. Type "Hello"           │                       │                          │
    │                           │                       │                          │
    │ 2. Encrypt (browser)      │                       │                          │
    │ ─────────────────────►    │                       │                          │
    │ 3. Send encrypted         │                       │                          │
    │ ══════════════════════►   │                       │                          │
    │                           │ 4. Send to Telegram   │                          │
    │                           │ ═════════════════════►│                          │
    │                           │                       │                          │
    │                           │ 5. Webhook callback   │                          │
    │                           │ ◄═════════════════════│                          │
    │                           │                       │                          │
    │                           │ 6. Route via Redis    │                          │
    │                           │ ─────────────────────────────────────────────►   │
    │                           │                       │   7. Receive encrypted   │
    │                           │                       │                          │
    │                           │                       │   8. Decrypt (browser)   │
    │                           │                       │                          │
    │                           │                       │   9. Translate en→da     │
    │                           │                       │                          │
    │                           │                       │  10. Display "Hej..."    │
    │                           │                       │                          │
    │                           │ 11. ACK               │                          │
    │                           │ ◄═════════════════════════════════════════════   │
    │                           │                       │                          │
    │                           │ 12. Delete message    │                          │
    │                           │ ═════════════════════►│                          │
    │                           │                       │                          │
```

---

## 🔑 Key Points

### What the Server Knows
- Room IDs (to route messages)
- Who is connected to which room
- Encrypted payloads (cannot decrypt)

### What the Server Does NOT Know
- Message content
- Encryption keys
- User real identities
- Language of messages

### What Telegram Knows
- Encrypted blobs are being sent
- Which Telegram group (but not which Enclawe room logically)

### What Telegram Does NOT Know
- Message content (encrypted)
- Who is chatting (anonymous identities)
- What language (encrypted)

---

## 🌍 Translation Flow

Translation happens **client-side**, after decryption:

```
┌─────────────────────────────────────────────────────────┐
│                   BOB'S BROWSER                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Received: {                                            │
│    "sender": "🔵 Blue Fox",                             │
│    "lang": "en",               ◄── Source language      │
│    "text": "Hello everyone!"                            │
│  }                                                      │
│                                                         │
│  Bob's language: "da"          ◄── Target language      │
│                                                         │
│  Call LibreTranslate:                                   │
│    POST /translate                                      │
│    { q: "Hello everyone!", source: "en", target: "da" } │
│                                                         │
│  Response: "Hej alle sammen!"                           │
│                                                         │
│  Display: 🔵 Blue Fox: Hej alle sammen!                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

If Bob writes back in Danish, Alice's browser translates `da→en`.

---

## ⏱️ Message Lifecycle

```
Created ──► Encrypted ──► Sent ──► Relayed ──► Delivered ──► Decrypted ──► DELETED
   │                                                              │            │
   └──────────────── Exists only for seconds ─────────────────────┘            │
                                                                               │
                                                             No trace remains ◄┘
```

Messages are deleted from Telegram after:
- All online recipients have ACKed, OR
- 30 seconds timeout (whichever comes first)

**There is no message history. Ever.**

---

## 🔐 Why This Is Secure

1. **Client-side encryption**: Keys never leave your browser
2. **Zero knowledge server**: Cannot decrypt even if compromised
3. **Telegram is blind**: Sees only ciphertext
4. **Ephemeral**: Nothing to subpoena, nothing to hack later
5. **No accounts**: Nothing to link to your identity
6. **Open source**: Verify the code yourself

---

## ⚠️ What This Does NOT Protect

- **Key sharing**: If you share the key insecurely, others can read
- **Compromised device**: Malware on your device can see decrypted messages
- **Malicious room members**: Anyone with the key can read
- **Traffic analysis**: Observers can see that communication is happening

See [[Security]] for full threat model.

---

## Next Steps

- [[Installation]] — Set up your own instance
- [[Security]] — Understand the threat model
- [[API Reference]] — Technical details