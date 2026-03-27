# n8n LinkedIn Post Generator

Automatically drafts LinkedIn posts every Tue/Wed/Thu at 9AM.

## How it works

1. Cron triggers at 9AM (Tue/Wed/Thu)
2. Fetches HackerNews, GitHub trending AI repos, Dev.to articles
3. Picks post type by day (news / hot take / project spotlight)
4. AI agent (GPT-4o-mini via OpenRouter) writes the post in your voice
5. Quality check (min 100 chars)
6. Saves to Notion + Google Sheets + sends to your Gmail

## Prerequisites

- n8n instance (self-hosted or cloud)
- OpenRouter account (free tier works)
- Notion integration + database
- Google Sheets OAuth2
- Gmail OAuth2

## Setup

1. Import `workflow/linkedin_post_generator.json` into n8n
2. Replace all placeholder IDs (see `.env.example`)
3. Connect your credentials in n8n for: OpenRouter, Gmail, Google Sheets, Notion
4. Activate the workflow

## Credentials needed in n8n

| Service       | Type         |
| ------------- | ------------ |
| OpenRouter    | API Key      |
| Gmail         | OAuth2       |
| Google Sheets | OAuth2       |
| Notion        | Bearer Token |
