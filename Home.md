<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to Enclawe 🛡️</h1>
<p>

<div><strong>Enclave + We = A safe space, together.</strong></div>

</p>
<p>Enclawe is a secure, encrypted, multilingual chat platform designed to protect your right to private communication in an age of mass surveillance.</p>

<hr>
<h3><strong>🔐 Privacy is a human right</strong></h3>
<h2>🎯 What is Enclawe?</h2>
<p>Enclawe lets you chat with anyone, anywhere, in any language — with complete privacy:</p>
<ul>
<li><strong>🔐 End-to-End Encrypted</strong>: Messages are encrypted in your browser before they leave your device</li>
<li><strong>🌍 Multilingual</strong>: Write in your language, others read in theirs (automatic translation)</li>
<li><strong>👻 Ephemeral</strong>: No message history, no logs, no persistence</li>
<li><strong>🎭 Anonymous</strong>: No accounts, no registration, random identities assigned</li>
<li><strong>📡 Telegram as Relay</strong>: Massive scalability, but Telegram sees only encrypted noise</li>
</ul>
<hr>
<h2>🚀 Quick Navigation</h2>

I want to... | Go to...
-- | --
Understand how it works | [[How It Works]]
Set up my own instance | [[Installation]]
Configure the system | [[Configuration]]
Understand the security model | [[Security]]
Contribute to the project | [[Contributing]]
Troubleshoot issues | [[Troubleshooting]]
Read the API docs | [[API Reference]]


<hr>
<h2>🤝 Get Involved</h2>
<p>Enclawe is a community project. We need:</p>
<ul>
<li>👨‍💻 <strong>Developers</strong> — Node.js, JavaScript, WebSocket, Redis</li>
<li>🎨 <strong>Designers</strong> — UI/UX improvements</li>
<li>📖 <strong>Writers</strong> — Documentation, translations</li>
<li>🔒 <strong>Security Researchers</strong> — Audit our code</li>
<li>📣 <strong>Advocates</strong> — Spread the word</li>
</ul>
<p>See [[Contributing]] to get started.</p>
<hr>
<h2>📜 License</h2>
<p>Enclawe is licensed under <strong>Apache 2.0</strong>. You are free to use, modify, and distribute.</p>
<hr>
<h2>🔗 Links</h2>
<ul>
<li><a href="https://github.com/YOUR_USERNAME/enclawe">GitHub Repository</a></li>
<li><a href="https://github.com/YOUR_USERNAME/enclawe/blob/main/ARCHITECTURE.md">Architecture Document</a></li>
<li><a href="https://www.patrick-breyer.de/en/posts/chat-control/">EU Chat Control Info</a></li>
<li><a href="https://libretranslate.com/">LibreTranslate</a></li>
</ul>
<hr>
&lt;p align="center"&gt;
  &lt;strong&gt;Your conversations. Your privacy. Your right.&lt;/strong&gt;
&lt;/p&gt;</body></html><!--EndFragment-->
</body>
</html># Welcome to Enclawe 🛡️

**Enclave + We = A safe space, together.**

Enclawe is a secure, encrypted, multilingual chat platform designed to protect your right to private communication in an age of mass surveillance.

---

## 🎯 What is Enclawe?

Enclawe lets you chat with anyone, anywhere, in any language — with complete privacy:

- **🔐 End-to-End Encrypted**: Messages are encrypted in your browser before they leave your device
- **🌍 Multilingual**: Write in your language, others read in theirs (automatic translation)
- **👻 Ephemeral**: No message history, no logs, no persistence
- **🎭 Anonymous**: No accounts, no registration, random identities assigned
- **📡 Telegram as Relay**: Massive scalability, but Telegram sees only encrypted noise

---

## 🚀 Quick Navigation

| I want to... | Go to... |
|--------------|----------|
| Understand how it works | [[How It Works]] |
| Set up my own instance | [[Installation]] |
| Configure the system | [[Configuration]] |
| Understand the security model | [[Security]] |
| Contribute to the project | [[Contributing]] |
| Troubleshoot issues | [[Troubleshooting]] |
| Read the API docs | [[API Reference]] |

---

## 🚨 Why Does This Exist?

### The EU Chat Control Threat

The European Union is advancing legislation that would:

- 🔍 Mandate **mass surveillance** of all private messages
- 🚫 Require **backdoors** in encrypted messaging
- 👁️ Force **client-side scanning** of your communications
- 📊 Enable **AI analysis** of every message you send

This is an unprecedented attack on privacy rights. Security experts worldwide have warned this would destroy encryption as we know it and create infrastructure for authoritarian surveillance.

**Enclawe is our response.**

We built a communication tool where:
- The server **never** sees your messages
- There are **no backdoors** to exploit
- Messages **don't persist** to be harvested later
- You don't need to **trust anyone** — verify the code yourself

> *"Privacy is not a crime. Private communication is a human right."*

---

## 🏗️ How It Works (Simple Version)

```
You type "Hello" ───► Encrypted in YOUR browser ───► Telegram (sees gibberish)
                                                            │
                                                            ▼
Friend sees "Hej" ◄─── Translated to their language ◄─── Decrypted in THEIR browser
```

1. You write a message
2. Your browser encrypts it (AES-256-GCM)
3. Encrypted blob goes to Telegram
4. Friend's browser receives the blob
5. Their browser decrypts it
6. Message is translated to their language
7. Message is deleted from Telegram

**At no point does any server see your actual message.**

---

## 📦 Components

| Component | Purpose |
|-----------|---------|
| **Web Client** | Browser-based UI, handles encryption/decryption |
| **Node.js Server** | WebSocket connections, routes messages |
| **Redis** | Temporary state, cross-server communication |
| **Telegram Bot** | Message relay (blind — sees only ciphertext) |
| **LibreTranslate** | Open-source translation (optional, self-hosted) |

---

## 🤝 Get Involved

Enclawe is a community project. We need:

- 👨‍💻 **Developers** — Node.js, JavaScript, WebSocket, Redis
- 🎨 **Designers** — UI/UX improvements
- 📖 **Writers** — Documentation, translations
- 🔒 **Security Researchers** — Audit our code
- 📣 **Advocates** — Spread the word

See [[Contributing]] to get started.

---

## 📜 License

Enclawe is licensed under **Apache 2.0**. You are free to use, modify, and distribute.

---

## 🔗 Links

- [[GitHub Repository](https://github.com/YOUR_USERNAME/enclawe)](https://github.com/YOUR_USERNAME/enclawe)
- [[Architecture Document](https://github.com/YOUR_USERNAME/enclawe/blob/main/ARCHITECTURE.md)](https://github.com/YOUR_USERNAME/enclawe/blob/main/ARCHITECTURE.md)
- [[EU Chat Control Info](https://www.patrick-breyer.de/en/posts/chat-control/)](https://www.patrick-breyer.de/en/posts/chat-control/)
- [[LibreTranslate](https://libretranslate.com/)](https://libretranslate.com/)

---

<p align="center">
  <strong>Your conversations. Your privacy. Your right.</strong>
</p>