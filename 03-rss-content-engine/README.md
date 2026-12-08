# RSS Content Engine (RSS Reader Without Duplicates)

## 🎯 Problem Solved
Following multiple RSS feeds manually is time-consuming, duplicates clutter archives, and raw HTML is unreadable for quick consumption. This workflow archives deduplicated, AI-structured summaries of every new article across all configured feeds.

## ⚙️ How it Works
Schedule Trigger (hourly) → Settings (sheet IDs, X days) → Fetch feed list (Sheets) → Loop feeds → RSS Feed Read → Combine with source name → Filter last X days → Loop articles → Dedupe check (Sheets) → Fetch webpage HTML → Extract body → Convert to Markdown → Chain LLM (Gemini 2.5 Flash) → Clean `<think>` tags → Append/Update in Sheets.

## 🛠️ Tech Stack
- n8n
- OpenRouter → Google Gemini 2.5 Flash
- Google Sheets (feeds + articles database)
- RSS Feed Read / HTML Extract / Markdown / HTTP Request nodes

## 🚀 Setup Instructions
1. Copy the Google Sheet template (linked inside the workflow's sticky note).
2. Import the `.json` file into your n8n instance.
3. Configure credentials: **Google Sheets OAuth2**, **OpenRouter API Key**.
4. Update the `Settings` node with your copied Sheet URLs.
5. Add RSS feeds in the `RSS FEEDS` tab (RSS NAME + RSS URL).
6. Adjust `Last X Days` (default: 31).
7. Activate the workflow.

## 🏆 Key Architectural Feature
**Two-layer deduplication** — an `IF` check that queries Google Sheets for the article link first, plus an `Append or Update` operation with `matchingColumns: ["link"]` as a safety net.

## 📝 Known Pre-Upload Notes
- None critical. Verify `Settings.Current Time` resolves correctly when both triggers (Manual + Schedule) run.

---
*Built by M. Issa Alahmed (Crown Castle)*