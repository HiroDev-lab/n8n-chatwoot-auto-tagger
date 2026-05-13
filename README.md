# n8n-chatwoot-auto-tagger

Scheduled bot that runs at 18h, scans open Chatwoot conversations and automatically applies the **obo** label to conversations that match defined criteria — feeding the follow-up pipeline.

## How it works

1. **Schedule Trigger** — fires every day at 18h (1h before the follow-up bot)
2. Paginates all open Chatwoot conversations
3. Filters conversations matching re-engagement criteria
4. Applies the obo label to qualifying conversations

## Stack

- [n8n](https://n8n.io) — workflow automation
- [Chatwoot](https://chatwoot.com) — customer support / WhatsApp messaging

## Setup

1. Import workflow.json into your n8n instance
2. Set your Chatwoot credentials:
   - YOUR_CHATWOOT_INSTANCE → your Chatwoot URL
   - YOUR_CHATWOOT_API_TOKEN → your API token
3. Activate the workflow

> **Tip:** Run this workflow together with [n8n-chatwoot-followup-bot](https://github.com/HiroDev-lab/n8n-chatwoot-followup-bot) for the full re-engagement pipeline.