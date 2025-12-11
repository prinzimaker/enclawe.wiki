<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security</h1>
<p>This document explains Enclawe's security model, threat analysis, and best practices.</p>
<hr>
<h2>🎯 Security Goals</h2>
<p>Enclawe is designed to achieve:</p>
<ol>
<li><strong>Confidentiality</strong>: Only intended recipients can read messages</li>
<li><strong>Integrity</strong>: Messages cannot be tampered with</li>
<li><strong>Anonymity</strong>: No link between users and real identities</li>
<li><strong>Ephemerality</strong>: No persistent record of conversations</li>
<li><strong>Zero Knowledge</strong>: Server operators cannot access message content</li>
</ol>
<hr>
<h2>🔐 Encryption Details</h2>
<h3>Algorithm: AES-256-GCM</h3>

Property | Value
-- | --
Algorithm | AES (Advanced Encryption Standard)
Key Size | 256 bits
Mode | GCM (Galois/Counter Mode)
IV Size | 96 bits (12 bytes)
Tag Size | 128 bits (16 bytes)


<hr>
<h2>📚 Further Reading</h2>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API">Web Crypto API</a></li>
<li><a href="https://csrc.nist.gov/publications/detail/sp/800-38d/final">AES-GCM NIST Specification</a></li>
<li><a href="https://ssd.eff.org/">EFF Surveillance Self-Defense</a></li>
<li><a href="https://www.torproject.org/">Tor Project</a></li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>[[How It Works]] — Technical flow</li>
<li>[[Configuration]] — Security-related settings</li>
<li>[[Troubleshooting]] — Common issues</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Security

This document explains Enclawe's security model, threat analysis, and best practices.

---

## 🎯 Security Goals

Enclawe is designed to achieve:

1. **Confidentiality**: Only intended recipients can read messages
2. **Integrity**: Messages cannot be tampered with
3. **Anonymity**: No link between users and real identities
4. **Ephemerality**: No persistent record of conversations
5. **Zero Knowledge**: Server operators cannot access message content

---

## 🔐 Encryption Details

### Algorithm: AES-256-GCM

| Property | Value |
|----------|-------|
| Algorithm | AES (Advanced Encryption Standard) |
| Key Size | 256 bits |
| Mode | GCM (Galois/Counter Mode) |
| IV Size | 96 bits (12 bytes) |
| Tag Size | 128 bits (16 bytes) |

**Why AES-256-GCM?**

- **AES-256**: Military-grade encryption, no known practical attacks
- **GCM Mode**: Provides both encryption AND authentication
- **Native Support**: Built into browsers via Web Crypto API
- **Performance**: Hardware-accelerated on modern CPUs

### Key Generation

```javascript
// 256-bit truly random key
const key = crypto.getRandomValues(new Uint8Array(32));
```

Keys are generated using the browser's cryptographically secure random number generator (`crypto.getRandomValues`), which sources entropy from the operating system.

### Encryption Process

```
┌─────────────────────────────────────────────────────────┐
│                                                          │
│  Plaintext: "Hello everyone!"                           │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────────────┐    │
│  │              AES-256-GCM                         │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────────────┐  │    │
│  │  │   Key   │  │   IV    │  │   Plaintext     │  │    │
│  │  │ 256-bit │  │ 96-bit  │  │                 │  │    │
│  │  │ (shared)│  │ (random)│  │                 │  │    │
│  │  └────┬────┘  └────┬────┘  └────────┬────────┘  │    │
│  │       │            │                │            │    │
│  │       └────────────┼────────────────┘            │    │
│  │                    │                             │    │
│  │                    ▼                             │    │
│  │         ┌─────────────────────┐                 │    │
│  │         │    Ciphertext +     │                 │    │
│  │         │    Auth Tag         │                 │    │
│  │         └─────────────────────┘                 │    │
│  └─────────────────────────────────────────────────┘    │
│       │                                                  │
│       ▼                                                  │
│  Output: IV || Ciphertext || Tag (base64)               │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### What GCM Provides

- **Confidentiality**: Ciphertext reveals nothing about plaintext
- **Integrity**: Any tampering is detected (authentication tag)
- **No Padding Oracle**: GCM is not vulnerable to padding attacks

---

## 🛡️ Threat Model

### What We Protect Against

| Threat | Mitigation |
|--------|------------|
| **Server compromise** | Server never has keys; cannot decrypt |
| **Telegram access** | Messages encrypted before reaching Telegram |
| **Network eavesdropping** | TLS + E2E encryption |
| **Replay attacks** | Unique IV per message; timestamps |
| **Message tampering** | GCM authentication tag |
| **User impersonation** | Server assigns identities |
| **Message persistence** | Auto-delete after delivery |
| **Room enumeration** | Long random room IDs; rate limiting |

### What We Do NOT Protect Against

| Threat | Explanation |
|--------|-------------|
| **Compromised device** | If attacker has access to your device, they see what you see |
| **Malware/keyloggers** | Browser-based encryption can't protect against OS-level attacks |
| **Compromised key sharing** | If you share the key insecurely, the room is compromised |
| **Malicious room members** | Anyone with the key can read all messages |
| **Traffic analysis** | Observers can see that communication is happening |
| **Screen capture** | Attacker with screen access sees decrypted messages |
| **Rubber hose cryptanalysis** | Physical coercion is outside our threat model |

### Assumptions

1. User's device is not compromised
2. Browser's Web Crypto API is correctly implemented
3. Key is shared through a secure channel
4. User verifies they're on the real Enclawe website

---

## 🔑 Key Management

### Key Lifecycle

```
Generation ──► Sharing ──► Use ──► Disposal
    │             │         │          │
    │             │         │          └── Room ends, key forgotten
    │             │         │              (never stored persistently)
    │             │         │
    │             │         └── Multiple messages encrypted/decrypted
    │             │
    │             └── User shares key OUT-OF-BAND
    │                 (NOT through Enclawe!)
    │
    └── Generated in creator's browser
        (crypto.getRandomValues)
```

### Key Storage

- **In Memory Only**: Keys exist only in browser memory (JavaScript variables)
- **sessionStorage**: May be used for session persistence (tab survives refresh)
- **Never localStorage**: Keys are never persisted long-term
- **Never Server**: Keys never touch the server

### Secure Key Sharing

**DO:**
- Share in person
- Use Signal or another E2E encrypted messenger
- Use encrypted email (PGP/GPG)
- Phone call (if you trust the network)

**DON'T:**
- Share via unencrypted email
- Share via SMS
- Post on social media
- Share through the same Telegram

---

## 🔒 Server Security

### Zero Knowledge Architecture

The server:

| Knows | Does NOT Know |
|-------|---------------|
| Room IDs exist | Encryption keys |
| Who is connected | Message content |
| Encrypted payloads | User real identities |
| Connection timestamps | Message language |

### Even If Server Is Compromised

An attacker with full server access can:
- See encrypted blobs (useless without keys)
- See room IDs
- See connection patterns
- Inject malicious JavaScript (if they modify client)

An attacker CANNOT:
- Decrypt past messages
- Decrypt future messages (without client compromise)
- Learn message content

### Defense in Depth

1. **Minimal data**: Server stores almost nothing
2. **Short-lived**: Data expires quickly (Redis TTL)
3. **Encrypted transit**: TLS everywhere
4. **No logs**: Production logging excludes message content

---

## 🌐 Network Security

### TLS Requirements

| Connection | TLS Required |
|------------|--------------|
| Client ↔ Server (WebSocket) | ✅ Required (wss://) |
| Server ↔ Telegram | ✅ Required (https://) |
| Telegram ↔ Server (webhook) | ✅ Required (https://) |
| Client ↔ LibreTranslate | ⚠️ Recommended |

### Certificate Validation

- Use valid certificates (Let's Encrypt is free)
- Don't disable certificate validation
- Consider certificate pinning for mobile apps

---

## 🎭 Anonymity

### Identity Assignment

Users don't choose their identity — the system assigns random identities:

```
🔵 Blue Fox
🟢 Green Wolf
🟣 Purple Bear
```

**Why?**
- Prevents impersonation
- Ensures visual distinction
- No real names leaked
- Can't claim to be someone you're not

### What's NOT Anonymous

- **IP Address**: Server sees your IP (use Tor/VPN if concerned)
- **Timing**: When you're online is observable
- **Browser Fingerprint**: Could potentially identify returning users

### Enhancing Anonymity

1. Use Tor Browser
2. Use a VPN
3. Use a fresh browser profile
4. Don't share identifying information in chat

---

## 📋 Security Best Practices

### For Users

1. **Verify the URL**: Make sure you're on the real Enclawe site
2. **Share keys securely**: Use a different, secure channel
3. **Use unique rooms**: Create new rooms for new conversations
4. **Leave when done**: Helps trigger cleanup
5. **Trust your device**: Don't use on shared/public computers
6. **Use Tor**: If anonymity is critical

### For Operators

1. **Keep updated**: Apply security patches promptly
2. **Use HTTPS**: Never run without TLS
3. **Secure Redis**: Password-protect, firewall
4. **Monitor logs**: Watch for anomalies
5. **Rate limit**: Prevent abuse
6. **Minimal permissions**: Run containers as non-root

### For Developers

1. **Review crypto code**: Ensure correct usage of [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)
2. **No key logging**: Never log keys or decrypted content
3. **Validate inputs**: Sanitize all user input
4. **Update dependencies**: Check for vulnerabilities
5. **Security audit**: Get external review

---

## 🐛 Vulnerability Disclosure

If you find a security vulnerability:

1. **DO NOT** open a public issue
2. Email: security@enclawe.example.com (or use GitHub's private reporting)
3. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

We will:
- Acknowledge within 48 hours
- Work on a fix
- Credit you (if desired)
- Not take legal action against good-faith researchers

---

## 📊 Security Comparison

| Feature | Enclawe | Telegram | WhatsApp | Signal |
|---------|---------|----------|----------|--------|
| E2E Encryption | ✅ Always | ⚠️ Optional | ✅ Always | ✅ Always |
| Server Zero-Knowledge | ✅ | ❌ | ❌ | ✅ |
| No Phone Number | ✅ | ❌ | ❌ | ❌ |
| No Account | ✅ | ❌ | ❌ | ❌ |
| Ephemeral Messages | ✅ Always | ⚠️ Optional | ⚠️ Optional | ⚠️ Optional |
| Open Source Client | ✅ | ✅ | ❌ | ✅ |
| Open Source Server | ✅ | ❌ | ❌ | ✅ |
| Self-Hostable | ✅ | ❌ | ❌ | ⚠️ Partial |

---

## 📚 Further Reading

- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)
- [[AES-GCM NIST Specification](https://csrc.nist.gov/publications/detail/sp/800-38d/final)](https://csrc.nist.gov/publications/detail/sp/800-38d/final)
- [[EFF Surveillance Self-Defense](https://ssd.eff.org/)](https://ssd.eff.org/)
- [[Tor Project](https://www.torproject.org/)](https://www.torproject.org/)

---

## Next Steps

- [[How It Works]] — Technical flow
- [[Configuration]] — Security-related settings
- [[Troubleshooting]] — Common issues