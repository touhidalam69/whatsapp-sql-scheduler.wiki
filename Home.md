**WhatsApp SQL Scheduler** is a Node.js application that automates sending and receiving WhatsApp messages using a **Microsoft SQL Server** database for scheduling and logging. The project uses `whatsapp-web.js` + Puppeteer to interact with WhatsApp Web and is production-ready with webpack + PM2. (See README.)

## Features
- Scheduled messaging driven by SQL Server tables.
- Attachment support (files encoded/stored or referenced).
- Configurable business hours and polling interval.
- Automated replies and incoming message logging.
- Structured logging (`combined.log`, `error.log`) and graceful shutdown.

## Quick links
- Getting Started
- Configuration
- Database Schema
- Usage Examples
- Troubleshooting
- Contributing
- Security

---
## Getting Started (high level)
**Prerequisites**
- Node.js (v14 or higher recommended). Refer to README. citeturn7view0
- Microsoft SQL Server (this project targets SQL Server). citeturn7view0
- Chrome/Chromium (for Puppeteer).

**Install & run**
```bash
git clone https://github.com/touhidalam69/whatsapp-sql-scheduler.git
cd whatsapp-sql-scheduler
npm install
npm start         # development
npm run build     # production bundle
```

For production run with PM2 (ecosystem.config.js provided). See README. citeturn7view0

---
## Configuration (.env)
The repo contains an `.env.example` with Microsoft SQL Server keys and runtime settings. Key names (as in `.env.example`):
- `DB_SERVER` — SQL Server hostname / instance
- `DB_USER` — DB user
- `DB_PASSWORD` — DB password
- `DB_DATABASE` — DB name
- `POLLING_INTERVAL_MS` — how often the app checks for pending messages
- `MESSAGE_BATCH_SIZE` — how many messages to process per batch
- `WORK_HOUR_START`, `WORK_HOUR_END` — allowed sending window (24h)
- `DEFAULT_REPLY_MESSAGE` — bot's automatic reply text
- `PUPPETEER_HEADLESS` — true/false for debug mode
(See `.env.example` in the repository.) citeturn7view3

---
## Database Schema (from `src/db/database_schema.sql`)
The application uses two main tables. I inspected `src/db/database_schema.sql` and summarised the schema below. citeturn6view0

### 1) `dbo.WP_MessgeSchedule` (outgoing messages / scheduler)
Columns (important ones):
- `ScheduleId` — `INT` IDENTITY starting at 10000000 (Primary Key)
- `ScheduleDate` — `DATETIME` NOT NULL (when to send)
- `WhatsappNo` — `NVARCHAR(50)` NULL (recipient; commonly `1234567890@c.us`)
- `MessageText` — `NVARCHAR(MAX)` NULL (text body)
- `FileName` — `NVARCHAR(500)` NULL (file name — default present in schema)
- `Attachment` — `NVARCHAR(MAX)` NULL (base64 or attachment data reference)
- `ScheduleBy` — `NVARCHAR(50)` NOT NULL (who scheduled it)
- `EntryDate` — `DATETIME` NOT NULL (when record was created)
- `DeliveryStatus` — `TINYINT` NOT NULL (0 = Pending, 1 = Success, 2 = Failed / Not Registered)
- `DeliveryDate` — `DATETIME` NULL (when delivered)
- `Status` — `NVARCHAR(1000)` NULL (human-friendly status/message)

Notes:
- The SQL defines a default constraint on `FileName` (e.g., `testfile.pdf`) and creates a nonclustered index `IX_WP_MessgeSchedule_ForSending` on `(DeliveryStatus, ScheduleDate)` to speed up lookups for pending messages. citeturn6view0

### 2) `dbo.WP_IncomingMessages` (incoming messages log)
Columns:
- `IncomingId` — `INT` IDENTITY(1,1) PRIMARY KEY
- `ReceivedAt` — `DATETIME` NOT NULL DEFAULT GETDATE()
- `WhatsappNo` — `NVARCHAR(50)` NOT NULL (sender)
- `MessageBody` — `NVARCHAR(MAX)` NULL

These two tables are what the application polls and writes to during runtime. citeturn6view0

---
## Usage Examples (SQL Server-style)

**Insert a scheduled text message (example):**
```sql
INSERT INTO dbo.WP_MessgeSchedule
(ScheduleDate, WhatsappNo, MessageText, ScheduleBy, EntryDate, DeliveryStatus)
VALUES (DATEADD(MINUTE, 5, GETDATE()), '8801712345678@c.us', 'Hello from SQL Scheduler!', 'system', GETDATE(), 0);
```
> Note: `DeliveryStatus = 0` means pending. The app updates `DeliveryStatus` to `1` on success and `2` on failed/not-registered.

**Log an incoming message (the app does this automatically):**
The `WP_IncomingMessages` table stores incoming messages; you usually don't need to insert here manually unless simulating.

---
## Troubleshooting (high level)
- **QR Authentication / session:** On first run a QR appears in terminal. Scan it and the session is saved (the README mentions `.wwebjs_auth` behavior). After first authentication you can run headless using saved session. citeturn7view0
- **Puppeteer timeouts / `net::ERR_CONNECTION_TIMED_OUT`:** Ensure network connectivity, allow higher launch timeout or run in non-headless mode for debugging (`PUPPETEER_HEADLESS=false` in `.env`). See logs (`error.log`) for details.
- **Messages not sending:** Verify `WP_MessgeSchedule.DeliveryStatus` (should be `0` for pending), ensure `WhatsappNo` formatting is correct (include `@c.us` if required by your setup), and ensure the app is running and logged into WhatsApp web.

---
## Contributing & Security
- Follow `CONTRIBUTING.md` for PR workflow and issue reporting. citeturn7view1
- Use the repository Security tab or the channel described in `SECURITY.md` to report vulnerabilities.