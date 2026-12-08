# Facebook Ad Spy (Apify + Gemini + OpenAI + Google Sheets)

## 🎯 Problem Solved
Ad agencies cannot manually monitor hundreds of competitor Facebook ads across text, image, and video formats. This workflow scrapes active ads, analyzes each type with the most suitable multimodal model, and stores every ad with an AI summary and rewritten ad copy.

## ⚙️ How it Works
Manual Trigger → Apify Ad Library Scraper (HTTP) → Filter (page likes > 1000) → Switch (Video / Image / Text) → per-type loops:
- **Video** → Download → Drive → 3-step Gemini resumable upload → Analyze (Gemini 2.0 Flash) → GPT-4.1 summary → Sheets
- **Image** → GPT-4o Vision → GPT-4.1 summary → Sheets
- **Text** → GPT-4.1 summary → Sheets

## 🛠️ Tech Stack
- n8n
- Apify (Facebook Ad Library actor)
- Google Gemini 2.0 Flash (video analysis)
- OpenAI GPT-4o (image vision) + GPT-4.1 (summary + rewritten copy)
- Google Drive (video staging)
- Google Sheets (ad intelligence database)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Replace placeholders in the JSON:
   - `<your-apify-api-key-here>` → your Apify key
   - `<yourApiKey>` (3×) → your Gemini API key
3. Configure credentials: **OpenAI**, **Google Drive**, **Google Sheets**.
4. Copy the Google Sheet template and update its ID in all 3 `Add as Type = *` nodes.
5. Adjust the `Filter For Likes` threshold (default: 1000) and the Apify search keyword.
6. Activate the workflow.

## 🏆 Key Architectural Feature
**Three-branch Switch with three dedicated `SplitInBatches` loops**, routing each ad type to its optimal multimodal model — Gemini 2.0 Flash for video, GPT-4o Vision for images, GPT-4.1 for text.

## 📝 Known Pre-Upload Notes
- 🟡 No deduplication on `ad_archive_id` — repeated runs will duplicate rows. Consider adding a Sheets lookup before append.
- 🟡 Video path is over-complex: Drive round-trip is unnecessary. Consider passing binary directly to Gemini.
- 🟡 `Wait3 = 15s` is fixed — for large videos, replace with polling Gemini file state (`ACTIVE`).

---
*Built by M. Issa Alahmed (Crown Castle)*