# WhatsApp SQL Scheduler

**WhatsApp SQL Scheduler** is a Node.js application that automates sending and receiving WhatsApp messages using a **Microsoft SQL Server** database for scheduling and logging.  
The project uses `whatsapp-web.js` + Puppeteer to interact with WhatsApp Web and is production-ready with webpack + PM2.  
(See [README](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/README.md)).

---

## ✨ Features
- 📅 Scheduled messaging driven by SQL Server tables.
- 📎 Attachment support (files encoded/stored or referenced).
- ⏰ Configurable business hours and polling interval.
- 🤖 Automated replies and incoming message logging.
- 📝 Structured logging (`combined.log`, `error.log`) and graceful shutdown.

---

## 🔗 Quick Links
- [🚀 Getting Started](#-getting-started-high-level)
- [⚙️ Configuration](#-configuration-env)
- [🗄️ Database Schema](#-database-schema-from-srcdbdatabase_schemasql)
- [💻 Usage Examples](#-usage-examples-sql-server-style)
- [🛠️ Troubleshooting](#-troubleshooting-high-level)
- [🤝 Contributing](#-contributing--security)

---

## 🚀 Getting Started (high level)
**Prerequisites**
- Node.js (v14 or higher recommended). Refer to [README].  
- Microsoft SQL Server (this project targets SQL Server).  
- Chrome/Chromium (for Puppeteer).

**Install & run**
```bash
git clone https://github.com/touhidalam69/whatsapp-sql-scheduler.git
cd whatsapp-sql-scheduler
npm install
npm start         # development
npm run build     # production bundle
```

For production run with PM2 (ecosystem.config.js provided). See [README].

---

## ⚙️ Configuration (.env)
The repo contains an [`.env.example`](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/.env.example)  
with Microsoft SQL Server keys and runtime settings.

| Key                  | Description                                   |
|----------------------|-----------------------------------------------|
| `DB_SERVER`          | SQL Server hostname / instance                |
| `DB_USER`            | DB user                                       |
| `DB_PASSWORD`        | DB password                                   |
| `DB_DATABASE`        | DB name                                       |
| `POLLING_INTERVAL_MS`| How often the app checks for pending messages |
| `MESSAGE_BATCH_SIZE` | How many messages to process per batch        |
| `WORK_HOUR_START`    | Allowed sending window start (24h)            |
| `WORK_HOUR_END`      | Allowed sending window end (24h)              |
| `DEFAULT_REPLY_MESSAGE` | Bot's automatic reply text                 |
| `PUPPETEER_HEADLESS` | true/false for debug mode                     |

---

## 🗄️ Database Schema (from `src/db/database_schema.sql`)
The application uses **two main tables**.  

### 1) `dbo.WP_MessgeSchedule` (outgoing messages / scheduler)
| Column         | Type            | Notes |
|----------------|-----------------|-------|
| `ScheduleId`   | INT IDENTITY PK | Starts at 10000000 |
| `ScheduleDate` | DATETIME NOT NULL | When to send |
| `WhatsappNo`   | NVARCHAR(50) NULL | Recipient (e.g., `1234567890@c.us`) |
| `MessageText`  | NVARCHAR(MAX) NULL | Text body |
| `FileName`     | NVARCHAR(500) NULL | Has default (`testfile.pdf`) |
| `Attachment`   | NVARCHAR(MAX) NULL | Base64 / reference |
| `ScheduleBy`   | NVARCHAR(50) NOT NULL | Who scheduled |
| `EntryDate`    | DATETIME NOT NULL | When created |
| `DeliveryStatus` | TINYINT NOT NULL | 0 = Pending, 1 = Success, 2 = Failed |
| `DeliveryDate` | DATETIME NULL | When delivered |
| `Status`       | NVARCHAR(1000) NULL | Human-friendly status |

🔹 Nonclustered index `IX_WP_MessgeSchedule_ForSending` on `(DeliveryStatus, ScheduleDate)`  
for efficient lookup of pending messages.

### 2) `dbo.WP_IncomingMessages` (incoming messages log)
| Column        | Type             | Notes |
|---------------|------------------|-------|
| `IncomingId`  | INT IDENTITY PK  | Auto increment |
| `ReceivedAt`  | DATETIME NOT NULL DEFAULT GETDATE() | Timestamp |
| `WhatsappNo`  | NVARCHAR(50) NOT NULL | Sender |
| `MessageBody` | NVARCHAR(MAX) NULL | Message content |

---

## 💻 Usage Examples (SQL Server-style)
**Insert a scheduled text message (example):**
```sql
INSERT INTO dbo.WP_MessgeSchedule
(ScheduleDate, WhatsappNo, MessageText, ScheduleBy, EntryDate, DeliveryStatus)
VALUES (DATEADD(MINUTE, 5, GETDATE()), '8801712345678@c.us',
'Hello from SQL Scheduler!', 'system', GETDATE(), 0);
```

> ℹ️ `DeliveryStatus = 0` → Pending.  
> The app updates `DeliveryStatus` → `1` on success, `2` on failed/not-registered.

**Incoming messages:**  
The app auto-writes to `WP_IncomingMessages`. No manual insert needed.

---

## 🛠️ Troubleshooting (high level)
- **QR Authentication / session:** On first run a QR appears in terminal. Scan once → session saved (`.wwebjs_auth`). Later you can run headless.  
- **Puppeteer timeouts / `net::ERR_CONNECTION_TIMED_OUT`:** Ensure network connectivity, raise timeout, or run `PUPPETEER_HEADLESS=false` for debugging. Logs (`error.log`) help.  
- **Messages not sending:** Check `DeliveryStatus` = 0, ensure correct `WhatsappNo` format (`@c.us` suffix), confirm session is active.

---

## 🤝 Contributing & Security
- See [CONTRIBUTING.md](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/CONTRIBUTING.md).  
- For vulnerabilities, follow [SECURITY.md](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/SECURITY.md).

---
