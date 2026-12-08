# Social Media Machine (LinkedIn + X Content Engine)

## 🎯 Problem Solved
Writing platform-specific posts manually is slow, and gathering competitor content ideas is ad-hoc. This workflow generates and auto-publishes platform-tailored posts to LinkedIn + X from a single title input, while separately saving high-engagement competitor drafts for review.

## ⚙️ How it Works
**[Pipeline A — Publish]**
Form Trigger (Basic Auth) → LangChain Agent (Gemini 2.0 Flash) + Structured Output Parser → parallel Post to X + Post to LinkedIn → Merge → Confirmation page with both URLs.

**[Pipeline B — Ideas]**
Schedule Trigger → Apify LinkedIn scrape → Filter (likes > 10) → OpenAI GPT-4o-mini → Google Sheets drafts → Slack notify.

## 🛠️ Tech Stack
- n8n
- Google Gemini 2.0 Flash (LangChain Agent)
- OpenAI GPT-4o-mini
- X (Twitter) API + LinkedIn API
- Apify (LinkedIn scraper)
- Google Sheets + Slack

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure credentials: **Google Gemini**, **OpenAI**, **X (Twitter)**, **LinkedIn** (update the `person` URN), **Apify**, **Google Sheets**, **Slack**.
3. Fix known gaps (see below) before running.
4. Activate the workflow.

## 🏆 Key Architectural Feature
**Strict Structured Output Parser enforcing per-platform schemas** — a single Gemini call must return LinkedIn `{post, hashtags[], call_to_action}` AND Twitter `{post, hashtags[], character_limit}` as separate nested objects.

## 📝 Known Pre-Upload Fixes
- 🔴 `Schedule Trigger` has `interval: [{}]` — empty object. Won't fire. Set to real cron (e.g., `{ field: "hours", hoursInterval: 24 }`).
- 🔴 `Generate Post Ideas (OpenAI)` has **no prompt** — the node will not produce meaningful output.
- 🔴 Replace placeholders: Apify task-id + token, Google Sheets ID, Slack channel.
- 🟡 `Merge combineAll` may produce `undefined` for one of the two confirmation URLs.

---
*Built by M. Issa Alahmed (Crown Castle)*