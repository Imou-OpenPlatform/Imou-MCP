English | [中文](README.zh.md)

# Imou MCP

**Connect Imou cameras with AI. Operate your devices through conversation.**

Imou MCP lets MCP-capable AI agents operate the Imou devices on your account through conversation. After you sign in and authorize with your Imou account, the agent can list devices, capture snapshots, control PTZ and motion detection settings, and query AI Insight alarms. You do not need to provide an `AppId` or `AppSecret` in chat.

This repository packages the official Imou remote MCP for the Gemini CLI extension gallery. It contains only the configuration that points to the hosted MCP service. It does not contain the server source code.

## What you can do

### Device overview

Get a paginated list of your devices with online status, model, SD card, and channel information.

> "List the online cameras on my Imou account and group them by name."

### Remote snapshot

Capture a snapshot from a device by serial number. The agent returns a short-lived image URL.

> "Take a snapshot from the living room camera, channel 0."

### Motion detection and PTZ

Read or change motion detection on/off, sensitivity, and schedules, and control PTZ.

> "Show the motion detection settings for the front door camera."

### AI Insight alarms and daily highlights

Query alarms in a time range. If the device has AI Insight or the related cloud storage enabled, you can also search messages by keyword, read daily reports, and open daily quick-view highlights.

> "Summarize the human-related alarms on this device from yesterday."

## Quick start

The agent must support MCP over Streamable HTTP with OAuth. Devices must already be bound to your Imou account, for example in the Imou app.

### MCP service URL

| Region | MCP URL |
| --- | --- |
| Overseas global entry (default) | `https://mcp.imoulife.com/mcp` |
| Overseas, East Asia | `https://mcp-sg.imoulife.com/mcp` |
| Overseas, Central Europe | `https://mcp-fk.imoulife.com/mcp` |
| Overseas, Western Americas | `https://mcp-vg.imoulife.com/mcp` |
| Mainland China (Hangzhou) | `https://mcp.imou.com/mcp` |

The overseas global entry routes to the best regional server for your location. The manifests in this repository use the overseas global entry by default.

Some AI platforms do not follow the redirect from the global entry, which can show up as an invalid URL or a failed connection. If that happens, use the regional URL that matches your account data center (Console → Basic information → My information). Remove the old connection, switch the URL, and authorize again. Do not mix the global URL with a regional URL, because OAuth does not cross regions.

### Option 1: Install from this repository

**Gemini CLI:**

```bash
gemini extensions install https://github.com/Imou-OpenPlatform/Imou-MCP
```

When the MCP server connects, complete the Imou account sign-in and authorization in your browser.

### Option 2: Add through configuration

For agents that use an MCP configuration file or settings page, merge the JSON below and complete Imou OAuth when prompted. You can rename the `imou` connection label if your product requires it.

```json
{
  "mcpServers": {
    "imou": {
      "type": "http",
      "url": "https://mcp.imoulife.com/mcp"
    }
  }
}
```

Some products use `serverUrl` instead of `url`. Keep the remote address unchanged:

```json
{
  "mcpServers": {
    "imou": {
      "serverUrl": "https://mcp.imoulife.com/mcp"
    }
  }
}
```

If your product uses a different top-level key, keep the remote address unchanged.

## Repository layout

| Path | Purpose |
| --- | --- |
| `gemini-extension.json` | Gemini CLI extension manifest (required at the repository root for the gallery). |
| `assets/logo.png` | Imou logo (360×360 original). |
| `README.md` / `README.zh.md` | English and Chinese documentation. |

## Capability overview

Tool names match the MCP identifiers. Responses are JSON strings.

| Category | Tool | Capability |
| --- | --- | --- |
| Device | `imou_device_list` | Paginated device list and status |
| Device | `imou_device_batch_detail` | Batch device details by serial number (1–50 devices) |
| Operate | `imou_operate_snapshot` | Snapshot; returns an image URL |
| Operate | `imou_operate_ptz` | PTZ pan, tilt, and zoom |
| Motion detection | `imou_motion_detection_enabled_get` / `_set` | Motion detection on/off |
| Motion detection | `imou_motion_detection_sensitivity_get` / `_set` | Motion detection sensitivity |
| Motion detection | `imou_motion_detection_plan_get` / `_set` | Motion detection schedule |
| AI Insight | `imou_alarm_message_list` | Alarm messages in a time range, with AI descriptions |
| AI Insight | `imou_alarm_message_search` | Keyword search over AI messages |
| AI Insight | `imou_alarm_daily_report` | Daily statistics and AI safety summary |
| AI Insight | `imou_alarm_ai_feedback` | Feedback on whether an AI description is accurate |
| AI Insight | `imou_daily_quick_view` | Daily highlights (clips or images) |

## Frequently asked questions

### Which AI agents can connect?

Any agent that supports MCP with Streamable HTTP, OAuth, and Bearer token injection can connect to Imou MCP. One Imou connection per agent is enough.

### What is the difference between MCP and the Open API?

MCP is for conversational agents. The service calls the open platform with your OAuth identity and exposes standard tools. Custom backends, batch jobs, and multi-tenant products should integrate the Open API directly.

### The URL is invalid or the connection fails.

This is usually because the platform does not follow the redirect from the overseas global entry. Check your data center in Console → Basic information → My information, remove the existing Imou MCP connection, paste the matching regional URL, and complete OAuth again.

### I get a 401 or an authorization error.

Run Imou OAuth again in the agent. If the problem continues, make sure the configured URL matches your data center. Agents that support token refresh usually renew access automatically; otherwise sign in again when the token expires.

### AI Insight tools are missing or return nothing.

Confirm that the device channel has AI Insight or the required cloud package enabled, and that the serial number and channel index are correct.

## Data and privacy

You decide which agent to connect and which Imou account to authorize. After OAuth, the agent can access device data within the granted scope. Actions you request, such as PTZ or motion detection settings, are applied to your devices or account.

Before using the service, read the Imou [API privacy policy](https://open.imoulife.com/book/08-platform/10.privacy.html) and understand how your AI platform handles conversation and tool-call data. Connect Imou MCP only on platforms you trust.

## Documentation

- Overseas: [Connect AI assistants to Imou MCP](https://open.imoulife.com/book/07-solutions/02.ai-assistant-mcp.html)
- Mainland China: [AI 助手接入乐橙 MCP](https://open.imou.com/document/solutions/mcp/)
