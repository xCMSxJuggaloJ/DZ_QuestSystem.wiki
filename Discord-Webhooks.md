# Discord Webhooks

Discord logging is optional and server-side. Configure:

```text
$profile:QuestSystem/config/webhooks.json
```

Never publish this file after adding a real webhook URL. The URL contains a private token.

## Configuration

```json
{
  "m_DiscordWebhookURL": "YOUR_DISCORD_WEBHOOK_URL_HERE",
  "m_Enabled": 0,
  "m_NotifyOnAccept": 1,
  "m_NotifyOnProgress": 0,
  "m_NotifyOnReady": 1,
  "m_NotifyOnClaim": 1,
  "m_NotifyOnAbandon": 1,
  "m_NotifyOnReputation": 1,
  "m_NotifyOnMilestone": 1,
  "m_NotifyOnAdmin": 1,
  "m_ProgressMinimumSeconds": 60,
  "m_BotName": "DayZ Quest Tracker",
  "m_AvatarURL": ""
}
```

## Setup

1. In Discord, open the target channel's integrations and create a webhook.
2. Copy the complete HTTPS webhook URL containing `/api/webhooks/`.
3. Stop the DayZ server.
4. Paste the URL into `m_DiscordWebhookURL`.
5. Set `m_Enabled` to `1`.
6. Enable or disable individual event toggles with `1` or `0`.
7. Start the server.
8. Open Admin Quest Control and press **Test Webhook**.

A Discord invite URL is not a webhook URL and will not work.

## Events

| Field | Event |
| --- | --- |
| `m_NotifyOnAccept` | Quest accepted |
| `m_NotifyOnProgress` | Objective progress; disabled by default to reduce noise |
| `m_NotifyOnReady` | Quest objectives completed |
| `m_NotifyOnClaim` | Rewards claimed |
| `m_NotifyOnAbandon` | Quest abandoned |
| `m_NotifyOnReputation` | Quest reward changed reputation |
| `m_NotifyOnMilestone` | Reputation milestone claimed |
| `m_NotifyOnAdmin` | Admin quest/reputation actions and reloads |

`m_ProgressMinimumSeconds` throttles progress messages for the same player and quest. Values below 10 are raised to 10 at runtime.

## Logs

Successful testing should produce entries similar to:

```text
[DZ_QuestSystem] Webhook queued. Event=TEST State=1.
[DZ_QuestSystem] Webhook delivered. Event=TEST.
```

Queued means the asynchronous request was accepted for sending. Look for delivered, failed, or timed-out status afterward. The private URL is intentionally not printed.

If webhooks worked before an update but stop afterward, compare the active profile file with the current schema. Early development builds used different field names.
