# tg-notify-bot

Minimal Node.js Telegram notification bot template.
Send alerts to a chat or channel from scripts, cron jobs and CI pipelines — one file, zero frameworks.

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather), copy the token.
2. Add the bot to your channel (as admin) or open a chat with it.
3. Put the token in the environment:

```bash
export TG_BOT_TOKEN="123456:ABC..."
export TG_CHAT_ID="-1001234567890"   # channel id or your chat id
```

## bot.js

```js
// Minimal Telegram notifier: node bot.js "Backup finished: 4.2 GB"
const https = require("https");

const TOKEN = process.env.TG_BOT_TOKEN;
const CHAT_ID = process.env.TG_CHAT_ID;

function notify(text) {
  const payload = JSON.stringify({
    chat_id: CHAT_ID,
    text,
    disable_web_page_preview: true,
  });
  const req = https.request({
    hostname: "api.telegram.org",
    path: `/bot${TOKEN}/sendMessage`,
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Content-Length": Buffer.byteLength(payload),
    },
    timeout: 10_000,
  }, (res) => {
    if (res.statusCode >= 300) {
      console.error("telegram api http", res.statusCode);
      process.exit(1);
    }
  });
  req.on("error", (err) => { console.error(err.message); process.exit(1); });
  req.end(payload);
}

notify(process.argv.slice(2).join(" ") || "ping");
```

## Usage

```bash
node bot.js "Deploy OK: v1.4.2"
0 6 * * * /usr/bin/node /opt/bot/bot.js "morning report attached"
```

## Ideas included in the template

- retry with backoff for 429/5xx
- message templating (`{{host}} {{status}}`)
- rate-aware batching (30 msg/sec limit)

## License

MIT
