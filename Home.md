======================================================================
# Page Title: Home
======================================================================

Welcome to the Wiki for the WhatsApp SQL Scheduler bot!

This Wiki provides in-depth documentation, tutorials, and guides to help you get the most out of this project. While the [README.md](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/README.md) provides a great starting point, this Wiki is the place for more detailed information.

## Navigation

-   **[Database Setup Guide](https://github.com/touhidalam69/whatsapp-sql-scheduler/wiki/Database-Setup-Guide)**: A detailed guide on how to set up and interact with the SQL Server database.
-   **[API Reference](https://github.com/touhidalam69/whatsapp-sql-scheduler/wiki/API-Reference)**: A reference for the functions and modules in the codebase.
-   **[Troubleshooting Guide](https://github.com/touhidalam69/whatsapp-sql-scheduler/wiki/Troubleshooting-Guide)**: A list of common problems and their solutions.
-   **[Advanced Configuration](https://github.com/touhidalam69/whatsapp-sql-scheduler/wiki/Advanced-Configuration)**: A guide for advanced users who want to customize the application further.

## Contributing

This Wiki is a community effort, and we welcome contributions. If you have a suggestion for a new page or an improvement to an existing one, please feel free to open an issue on GitHub to discuss it.


======================================================================
# Page Title: Database Setup Guide
======================================================================

This guide provides a detailed walkthrough of how to set up and interact with the SQL Server database used by the WhatsApp SQL Scheduler bot.

## Schema Overview

The application uses two main tables:

-   `WP_MessgeSchedule`: For scheduling outgoing messages.
-   `WP_IncomingMessages`: For logging all incoming messages.

The complete schema can be found in the [`database_schema.sql`](https://github.com/touhidalam69/whatsapp-sql-scheduler/blob/main/src/db/database_schema.sql) file.

### `WP_MessgeSchedule` Table

This table is the core of the message scheduling functionality. Here's a more detailed breakdown of its columns:

| Column           | Description                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------- |
| `ScheduleId`     | The primary key for the table.                                                                          |
| `ScheduleDate`   | The date and time when the message should be sent. The scheduler will pick up any messages where this timestamp is in the past. |
| `WhatsappNo`     | The recipient's WhatsApp number in the format `[country_code][phone_number]@c.us` (e.g., `1234567890@c.us`). |
| `MessageText`    | The text content of the message.                                                                        |
| `FileName`       | The name of the file to be sent as an attachment (e.g., `invoice.pdf`).                                 |
| `Attachment`     | The base64 encoded string of the file to be sent as an attachment.                                      |
| `DeliveryStatus` | The status of the message: `0` (Pending), `1` (Success), `2` (Failed/Not Registered).                     |

### `WP_IncomingMessages` Table

This table is used to log all incoming messages for your records.

| Column        | Description                                       |
| ------------- | ------------------------------------------------- |
| `IncomingId`  | The primary key for the table.                    |
| `ReceivedAt`  | The timestamp when the message was received.      |
| `WhatsappNo`  | The sender's WhatsApp number.                     |
| `MessageBody` | The content of the incoming message.              |

## Manually Scheduling a Message

To test the scheduler, you can manually insert a row into the `WP_MessgeSchedule` table. Here's an example SQL query:

```sql
INSERT INTO WP_MessgeSchedule (ScheduleDate, WhatsappNo, MessageText, ScheduleBy, DeliveryStatus)
VALUES (GETDATE(), '1234567890@c.us', 'This is a test message from the scheduler.', 'Admin', 0);
```

This will schedule a message to be sent immediately to the specified WhatsApp number.


======================================================================
# Page Title: API Reference
======================================================================

This page provides a reference for the key functions and modules in the codebase.

## Database Operations (`src/db/operation.js`)

This module contains all the functions for interacting with the SQL Server database.

### `readScheduleMessage()`

-   **Description**: Fetches a batch of pending messages from the `WP_MessgeSchedule` table that are due to be sent.
-   **Parameters**: None.
-   **Returns**: An array of message objects.

### `updateDeliveryStatus(ScheduleId, DeliveryStatus, Status)`

-   **Description**: Updates the delivery status of a message in the `WP_MessgeSchedule` table.
-   **Parameters**:
    -   `ScheduleId` (INT): The ID of the message to update.
    -   `DeliveryStatus` (TINYINT): The new delivery status (`0`, `1`, or `2`).
    -   `Status` (NVARCHAR): A string describing the status (e.g., "Success", "Failed").
-   **Returns**: The number of rows affected.

### `logIncomingMessage(whatsappNo, messageBody)`

-   **Description**: Logs an incoming message to the `WP_IncomingMessages` table.
-   **Parameters**:
    -   `whatsappNo` (NVARCHAR): The sender's WhatsApp number.
    -   `messageBody` (NVARCHAR): The content of the incoming message.
-   **Returns**: The number of rows affected.


======================================================================
# Page Title: Troubleshooting Guide
======================================================================

This guide provides solutions to common problems you might encounter while using the application.

### QR Code Not Appearing in Terminal

-   **Problem**: You run the application, but you don't see a QR code.
-   **Solution**:
    -   If you are running with `npm run start:prod`, the QR code is not printed to the terminal directly. You need to view the PM2 logs with the command `pm2 logs whatsapp-bot`.
    -   If you are running with `npm start` or `node dist/bundle.js`, make sure your terminal window is wide enough to display the QR code.

### Database Connection Error: "self-signed certificate"

-   **Problem**: You get an error message that says `Failed to connect to ... - self-signed certificate`.
-   **Solution**: This means your SQL Server is using a self-signed certificate. The application has been configured to trust self-signed certificates, but you need to make sure you have the latest version of the code and have run `npm install` and `npm run build`.

### Messages Not Being Sent

-   **Problem**: You have scheduled messages in the database, but they are not being sent.
-   **Solution**:
    -   Check the application logs (`combined.log` and `error.log`) for any error messages.
    -   Make sure the `ScheduleDate` is in the past.
    -   Make sure the current time is within the `WORK_HOUR_START` and `WORK_HOUR_END` defined in your `.env` file.
    -   Make sure the `DeliveryStatus` of the message is `0` (Pending).


======================================================================
# Page Title: Advanced Configuration
======================================================================

This guide provides information for advanced users who want to customize the application further.

### PM2 Configuration (`ecosystem.config.js`)

The `ecosystem.config.js` file allows you to configure how PM2 runs your application. Here are some of the key options:

-   `name`: The name of your application in PM2.
-   `script`: The path to the script that PM2 should run.
-   `instances`: You can set this to `max` to run your application in cluster mode and take advantage of all available CPU cores.
-   `exec_mode`: Set this to `cluster` to enable cluster mode.

**Example of cluster mode configuration**:
```javascript
module.exports = {
  apps : [{
    name   : "whatsapp-bot",
    script : "dist/bundle.js",
    instances: "max",
    exec_mode: "cluster",
    env_production: {
       NODE_ENV: "production"
    }
  }]
}
```

### Webpack Configuration (`webpack.config.js`)

The `webpack.config.js` file configures how your application is bundled.

-   `target`: This is set to `node` because this is a Node.js application.
-   `entry`: The entry point of your application.
-   `output`: The path and filename of the bundled output.
-   `externals`: This is configured to exclude `node_modules` from the bundle. This is a good practice for Node.js applications as it reduces the bundle size and the dependencies can be loaded at runtime.
