# Frequently Asked Questions

Answers to common questions about Enclawe.

---

## 🔒 Privacy & Security

### Is Enclawe really secure?

**Yes, with caveats.**

Enclawe uses AES-256-GCM encryption, the same standard used by governments and militaries. The encryption happens **in your browser** — the server never sees your messages.

However, security depends on:
- Keeping your room key secret
- Using a secure channel to share the key
- Trusting your device isn't compromised

See [[Security]] for the full threat model.

---

### Can the Enclawe server read my messages?

**No.**

The server only sees encrypted blobs. It doesn't have the encryption keys — those exist only in participants' browsers.

Even if someone compromised the server completely, they would only get ciphertext they cannot decrypt.

---

### Can Telegram read my messages?

**No.**

Telegram acts as a "blind relay." It carries encrypted data it cannot decrypt. Telegram sees something like:

```
{"r":"METEOR-7291","p":"U2FsdGVkX1+8J3nK9xM2Kq..."}
```

This is meaningless without the room key, which Telegram never has.

---

### Why should I trust Enclawe?

**You don't have to trust us — verify.**

1. **Open Source**: All code is public. Read it.
2. **Client-Side Encryption**: Verify in browser DevTools that encryption happens locally
3. **Zero Knowledge**: Server never receives keys
4. **Self-Hostable**: Run your own instance if you don't trust ours

---

### What if law enforcement demands my messages?

**We don't have them.**

- Messages are encrypted with keys we don't have
- Messages are deleted after delivery
- We don't store message history
- We don't require accounts or identification

There's nothing to hand over.

---

### Is Enclawe anonymous?

**Partially.**

What's anonymous:
- No account or registration required
- Random identities assigned (🔵 Blue Fox)
- No phone number or email needed

What's NOT anonymous:
- Your IP address is visible to the server
- Traffic patterns are observable
- Your ISP knows you're using Enclawe

For stronger anonymity, use Tor Browser.

---

## 💬 Using Enclawe

### How do I create a room?

1. Open Enclawe
2. Click "Create Room"
3. You'll receive a Room ID (e.g., `METEOR-7291`) and a Key
4. Share BOTH with your chat partner through a secure channel

---

### How do I join a room?

1. Get the Room ID and Key from the room creator
2. Open Enclawe
3. Enter the Room ID and Key
4. Select your language
5. Click "Join"

---

### Why do I need to share two things (Room ID and Key)?

**Security through separation.**

- **Room ID**: Routes your message to the right place
- **Key**: Decrypts the message

If someone intercepts just the Room ID, they can't read messages. If someone gets just the Key, they don't know which room to join.

---

### Can I see message history when I join?

**No.**

Enclawe is ephemeral by design. If you weren't online when a message was sent, you don't receive it. There's no history to retrieve.

This is a feature, not a bug — it ensures no persistent record exists.

---

### Why are identities like "🔵 Blue Fox" instead of names?

**To prevent impersonation.**

If you could choose your name, someone could pretend to be someone else. The system assigns random identities, so you always know who you're talking to within a session.

---

### What happens if I disconnect?

- Your identity might change when you reconnect
- You won't receive messages sent while disconnected
- You can rejoin the same room if you have the Room ID and Key

---

### How many people can be in a room?

**No hard limit**, but practical considerations:

- Translation scales linearly (more users = more API calls)
- UI designed for small groups (2-10 people)
- Very large groups might experience delays

---

### Can I use Enclawe on mobile?

**Yes**, through the web browser.

- Works on Chrome, Firefox, Safari mobile
- No native app (yet)
- Same features as desktop

---

## 🌍 Translation

### How does translation work?

1. You type in your language (e.g., English)
2. Your browser encrypts the message with language tag (`lang: "en"`)
3. Other users decrypt and see the language tag
4. Their browser translates to their preferred language

Translation happens **client-side**, after decryption.

---

### What languages are supported?

Default: English, Spanish, French, German, Italian, Portuguese, Chinese, Japanese, Korean, Arabic, Russian, Danish, Dutch, Polish

The full list depends on the LibreTranslate configuration. Self-hosters can add more.

---

### Is translation accurate?

Enclawe uses LibreTranslate, an open-source neural machine translation system. Quality is good for common languages but may vary for:

- Rare language pairs
- Technical jargon
- Idioms and slang
- Very long texts

For critical communication, consider noting your original language.

---

### Can I disable translation?

**Yes.**

- If you and your chat partner speak the same language, no translation occurs
- Self-hosters can disable LibreTranslate entirely
- Client can be configured to skip translation

---

## ⚙️ Technical

### What encryption does Enclawe use?

**AES-256-GCM** (Advanced Encryption Standard, 256-bit key, Galois/Counter Mode)

- AES-256: Same encryption used by governments
- GCM: Provides both confidentiality and integrity
- 96-bit IV (Initialization Vector) per message
- 128-bit authentication tag

---

### Why use Telegram as a relay?

1. **Scalability**: Telegram handles millions of messages
2. **Reliability**: 99.9%+ uptime
3. **Free**: No infrastructure costs
4. **Global**: Works everywhere Telegram works

And importantly: **Telegram only sees encrypted data**.

---

### Can I self-host Enclawe?

**Absolutely!** That's the point.

See [[Installation]] for setup instructions. You need:
- A server (VPS, cloud, or local)
- Docker (recommended)
- A Telegram bot token
- (Optional) HTTPS for production

---

### What happens to deleted messages?

Messages are deleted from Telegram after:
1. All online recipients acknowledge receipt, OR
2. 30 seconds timeout (configurable)

After deletion, no copy exists anywhere — not on Telegram, not on our servers, not in any database.

---

### Is there an API?

**Yes.** See [[API Reference]] for:
- WebSocket protocol
- HTTP endpoints
- Encryption functions
- Redis data structures

---

## 🚨 EU Chat Control

### What is EU Chat Control?

A proposed EU regulation (CSAR) that would:
- Require platforms to scan all private messages
- Mandate backdoors in encryption
- Enable mass surveillance of citizens

---

### How does Enclawe resist Chat Control?

1. **Client-side encryption**: Scanning would require compromising every user's device
2. **No backdoors**: Encryption keys never touch our servers
3. **Open source**: Anyone can verify there's no backdoor
4. **Self-hostable**: Can't be forced to comply if you run your own
5. **Ephemeral**: Nothing persists to be scanned retroactively

---

### Is using Enclawe legal?

**Encryption is legal** in most jurisdictions, including the EU.

Using encryption for private communication is a fundamental right. Enclawe doesn't facilitate illegal activity — it protects legal, private communication.

---

### What can I do about Chat Control?

1. **Contact your MEPs** (Members of European Parliament)
2. **Support digital rights organizations** (EFF, EDRi, etc.)
3. **Spread awareness** about the dangers
4. **Use and promote** privacy-preserving tools

---

## 🤝 Contributing

### How can I help?

- **Code**: See [[Contributing]]
- **Documentation**: Improve these wiki pages
- **Translation**: Help translate the UI
- **Testing**: Report bugs
- **Spread the word**: Tell others about Enclawe

---

### I found a security vulnerability. What do I do?

**DO NOT** open a public issue.

Email: security@enclawe.example.com (or use GitHub's private vulnerability reporting)

We will respond within 48 hours.

---

### Is there a roadmap?

Community-driven. Priority areas:
- Mobile apps (React Native / Flutter)
- File sharing
- Voice messages
- More languages
- Accessibility improvements

Check GitHub Issues for current discussions.

---

## ❓ Other Questions

### Why "Enclawe"?

**Enclave** (a protected, isolated space) + **We** (together).

A safe space we create together.

---

### Who made this?

Enclawe is a community project by people who believe privacy is a human right.

---

### How is this funded?

Currently: volunteer time and personal resources.

No VC funding, no ads, no data selling. Ever.

---

### Still have questions?

- Check [[Troubleshooting]] for technical issues
- Open a [[GitHub Discussion](https://github.com/YOUR_USERNAME/enclawe/discussions)](https://github.com/YOUR_USERNAME/enclawe/discussions)
- Read the [[Security]] page for privacy concerns

---

<p align="center">
  <strong>Privacy is not a crime. 🛡️</strong>
</p>