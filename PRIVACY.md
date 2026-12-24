# Loom Privacy Statement

Loom is designed to run locally on your machine with minimal external communication.

## What Loom Contacts
- **Update check**: By default, Loom fetches only the static, Ed25519-signed release manifest at `https://releases.aurakl.ai/loom/manifest.json` (~1 KB) at most once every 12 hours to detect newer versions.
- **Model providers you configure**: When you run tasks, requests go only to the AI model endpoints you explicitly configure in `.env` or `config/models.yaml`.

## What Loom Never Uploads
Loom does **not** collect or upload your source code, prompts, tool outputs, local checkpoints (`~/.loom_data`), or business data to Aurakl.

## Disabling Update Checks
Set the environment variable below to disable automatic startup update checks completely (for example, in air-gapped environments):

```sh
export LOOM_NO_UPDATE_CHECK=1
```

Questions? Contact `support@aurakl.ai`.
