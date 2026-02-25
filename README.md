# Antigravity Plugin (OpenClaw)

OAuth provider plugin for **Google Antigravity** (Cloud Code Assist).

Rescued from [openclaw/openclaw](https://github.com/openclaw/openclaw) after removal in commit `382fe80` ("refactor!: remove google-antigravity provider support").

## Setup

1. Create Google OAuth credentials at [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

3. Install and enable the plugin:

```bash
openclaw plugins install @openclaw/antigravity-plugin
openclaw plugins enable antigravity-plugin
```

Restart the Gateway after enabling.

## Authenticate

```bash
openclaw models auth login --provider google-antigravity --set-default
```

## Notes

- Antigravity uses Google Cloud project quotas.
- If requests fail, ensure Gemini for Google Cloud is enabled.
