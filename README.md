# Antigravity Plugin (OpenClaw)

OAuth provider plugin for **Google Antigravity** (Cloud Code Assist).

Rescued from [openclaw/openclaw](https://github.com/openclaw/openclaw) after removal in commit `382fe80` ("refactor!: remove google-antigravity provider support").

## Install

Clone the repo and install from the local path:

```bash
git clone https://github.com/Oceanswave/openclaw-antigravity-plugin.git
openclaw plugins install ./openclaw-antigravity-plugin
openclaw plugins enable antigravity-plugin
```

Or link it for development (no copy):

```bash
openclaw plugins install -l ./openclaw-antigravity-plugin
```

Restart the Gateway after enabling.

## Configure

1. Create Google OAuth credentials at [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Set the environment variables before starting the Gateway:

```bash
export ANTIGRAVITY_CLIENT_ID="your-client-id.apps.googleusercontent.com"
export ANTIGRAVITY_CLIENT_SECRET="your-client-secret"
```

See `.env.example` for all available options.

## Authenticate

```bash
openclaw models auth login --provider google-antigravity --set-default
```

## Notes

- Antigravity uses Google Cloud project quotas.
- If requests fail, ensure Gemini for Google Cloud is enabled.
