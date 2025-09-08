
# 🏠 Home

**WhatsApp SQL Scheduler** is a Node.js-based automation tool that allows you to **schedule WhatsApp messages directly from an SQL database**.  
It uses **Puppeteer** to interact with [web.whatsapp.com](https://web.whatsapp.com/) and supports flexible scheduling, logging, and error handling.

---

## ✨ Features
- ⏰ Schedule WhatsApp messages from SQL queries  
- 🤖 Automate with Puppeteer (headless browser)  
- 📝 Send both text and media messages  
- 📊 Logging & error tracking  
- ⚡ Run in production with **PM2**  
- 🗄️ Database-driven control for businesses  

---

## 📂 Quick Links
- [Getting Started](./Getting-Started)  
- [Configuration](./Configuration)  
- [Database Schema](./Database-Schema)  
- [Usage Examples](./Usage-Examples)  
- [Troubleshooting](./Troubleshooting)  
- [Contributing](./Contributing)  

---

# 🚀 Getting Started

<details>
  <summary><b>🔧 Prerequisites</b></summary>

- Node.js **v16+**  
- PostgreSQL / SQL Server  
- Google Chrome / Chromium  
</details>

---

## ⚡ Installation
```bash
git clone https://github.com/touhidalam69/whatsapp-sql-scheduler.git
cd whatsapp-sql-scheduler
npm install
```

---

## ▶️ Run in Development
```bash
npm run dev
```

---

## 🏗️ Run in Production (PM2)
```bash
npm install -g pm2
pm2 start src/index.js --name whatsapp-scheduler
pm2 logs whatsapp-scheduler
```

---

# ⚙️ Configuration

All environment variables are stored in `.env`.

```ini
DB_HOST=localhost
DB_PORT=5432
DB_USER=youruser
DB_PASS=yourpass
DB_NAME=whatsapp_scheduler

WHATSAPP_SESSION=session.json
MESSAGE_INTERVAL=15000
MAX_RETRY=3
```

---

<table>
  <tr><th>Key</th><th>Description</th></tr>
  <tr><td><code>DB_*</code></td><td>Database connection</td></tr>
  <tr><td><code>WHATSAPP_SESSION</code></td><td>Path to session file (avoids QR scan each time)</td></tr>
  <tr><td><code>MESSAGE_INTERVAL</code></td><td>Delay between messages (ms)</td></tr>
  <tr><td><code>MAX_RETRY</code></td><td>Retry attempts on failure</td></tr>
</table>

---

# 🗄️ Database Schema

## ✅ Messages Table
<table>
  <tr><th>Column</th><th>Type</th><th>Description</th></tr>
  <tr><td>id</td><td>INT PK</td><td>Auto-increment message ID</td></tr>
  <tr><td>phone</td><td>VARCHAR</td><td>Recipient phone number (with country code)</td></tr>
  <tr><td>message</td><td>TEXT</td><td>Message content</td></tr>
  <tr><td>status</td><td>VARCHAR</td><td><code>pending</code>, <code>sent</code>, <code>failed</code></td></tr>
  <tr><td>scheduled_at</td><td>TIMESTAMP</td><td>When the message should be sent</td></tr>
  <tr><td>sent_at</td><td>TIMESTAMP</td><td>Actual sent time</td></tr>
  <tr><td>retry_count</td><td>INT</td><td>Retries attempted</td></tr>
</table>

---

## ✅ Message Log Table
Keeps track of sent messages & errors. Useful for **debugging**.

---

# 📲 Usage Examples

## 🔹 Send Text
```sql
INSERT INTO messages (phone, message, status, scheduled_at)
VALUES ('+8801712345678', 'Hello from SQL Scheduler!', 'pending', NOW() + INTERVAL '5 minutes');
```

---

## 🔹 Send Media
```sql
INSERT INTO messages (phone, message, file_path, status, scheduled_at)
VALUES ('+8801712345678', 'Check the attached file.', '/files/report.pdf', 'pending', NOW());
```

---

# 🛠️ Troubleshooting

<details>
  <summary><b>❌ Puppeteer Timeout</b></summary>

Error:
```
net::ERR_CONNECTION_TIMED_OUT at https://web.whatsapp.com/
```

✅ Fix:  
- Check internet connection  
- Increase Puppeteer launch timeout:
```js
puppeteer.launch({ timeout: 60000 });
```
</details>

---

<details>
  <summary><b>❌ QR Code Not Showing</b></summary>

- Delete `session.json`  
- Restart the app  
- Re-scan QR code  
</details>

---

<details>
  <summary><b>❌ Messages Not Sending</b></summary>

- Ensure status is `pending` in DB  
- WhatsApp Web must be logged in  
- Use correct country code (`+880` for BD, etc.)  
</details>

---

# 🤝 Contributing

We welcome contributions!  

1. Fork the repo  
2. Create a feature branch  
3. Commit & push  
4. Submit a Pull Request  

See [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md).  

---

# 🔒 Security Policy

- Report vulnerabilities via GitHub Security tab or email  
- See [SECURITY.md](../blob/main/SECURITY.md)  
