# Chatwoot Integration

AZ-WAP integrates with [Chatwoot](https://www.chatwoot.com/) to sync WhatsApp conversations with your support platform.

## ⚠️ Critical Configuration Warning

> **DO NOT enable the Chatwoot Agent Bot feature in Chatwoot's inbox settings.**
> 
> AZ-WAP has its own **internal bot control system** that:
> - Prevents duplicate message sends
> - Avoids delayed API calls
> - Manages conversation state internally
> 
> Enabling Chatwoot's native bot will cause **message loops and duplicates**.

## Configuration

### Required Fields

| Field | Description |
|-------|-------------|
| `chatwoot_base_url` | Your Chatwoot instance URL (e.g., `https://app.chatwoot.com`) |
| `chatwoot_account_id` | Your Chatwoot account ID |
| `chatwoot_inbox_id` | The API inbox ID for WhatsApp |
| `chatwoot_account_token` | Account-level API token |
| `chatwoot_enabled` | Set to `true` to activate |

### Optional Fields

| Field | Description |
|-------|-------------|
| `chatwoot_bot_token` | Bot token for outgoing messages (recommended) |
| `chatwoot_inbox_identifier` | Inbox identifier (auto-resolved if not provided) |

### API Configuration

```bash
PUT /instances/{id}/chatwoot
Content-Type: application/json

{
  "base_url": "https://your-chatwoot.com",
  "account_id": "1",
  "inbox_id": "5",
  "account_token": "your-account-token",
  "bot_token": "your-bot-token",
  "enabled": true
}
```

## How It Works

### Incoming Messages (WhatsApp → Chatwoot)
1. User sends message to WhatsApp
2. AZ-WAP receives the message
3. Message is forwarded to Chatwoot as `incoming`
4. Contact and conversation are created/updated automatically

### Outgoing Messages (Bot → Chatwoot)
1. AI Bot generates response
2. Response is sent to WhatsApp
3. Response is forwarded to Chatwoot as `outgoing` with `from_bot: true`
4. Bot token is used (if configured) to properly attribute the message

## Why Use Bot Token?

The `chatwoot_bot_token` ensures:
- Outgoing bot messages are properly attributed
- Message deduplication works correctly
- Chatwoot UI shows bot messages distinctly

It is also **recommended** because when outgoing messages are sent using the **account access token** (`chatwoot_account_token`), Chatwoot may display the sender as a regular **account user/agent**. Using a dedicated **bot token** makes it much easier to identify:

- **When the chatbot is replying**
- **When a human agent is replying**

## Message Flow Diagram

```
┌──────────┐     ┌─────────┐     ┌──────────┐
│ WhatsApp │────►│ AZ-WAP  │────►│ Chatwoot │
│   User   │     │         │     │  Inbox   │
└──────────┘     │  Bot    │     └──────────┘
                 │ Control │          │
                 │         │◄─────────┘
                 └─────────┘   (Webhook - filtered)
                      │
                      ▼
              ┌──────────────┐
              │ Bot Response │
              │ (if enabled) │
              └──────────────┘
```

## Webhook Filtering

AZ-WAP automatically filters Chatwoot webhooks to prevent loops:
- Messages with `from_bot: true` are ignored
- Outgoing messages originated by AZ-WAP are not re-sent

## Troubleshooting

### Duplicate Messages
- Verify Chatwoot Agent Bot is **disabled**
- Check if `from_bot` attribute is being set

### Messages Not Appearing
- Verify `chatwoot_enabled: true`
- Check account token permissions
- Verify inbox ID matches the API inbox

### Bot Replies Not Attributed
- Configure `chatwoot_bot_token`
- Ensure bot is assigned to the instance
