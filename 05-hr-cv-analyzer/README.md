# HR CV Analyzer (AI-Focused Automation Pipeline)

## 🎯 Problem Solved
Sorting CVs manually is slow and inconsistent, and comparing every candidate against a fixed job profile is hard to standardize. This workflow extracts, summarizes, scores, and archives every submitted CV automatically.

## ⚙️ How it Works
Form Trigger (Name + Email + CV PDF) → Extract PDF → **[Parallel]** Upload CV to Drive + Information Extractor (Qualifications) + Information Extractor (Personal Data) → Merge → Chain Summarization (≤100 words) → Set Profile Wanted → Chain LLM HR Expert (GPT-4o-mini) + Structured Output Parser → Append row to Google Sheets (12 columns).

## 🛠️ Tech Stack
- n8n
- OpenAI GPT-4o-mini
- Google Drive (CV archive)
- Google Sheets (candidate database)
- Information Extractor / Chain LLM / Structured Output Parser (LangChain)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure credentials: **Google Drive OAuth2**, **Google Sheets OAuth2**, **OpenAI**.
3. Fix known field-name mismatches (see below) before running.
4. Update the `Profile Wanted` node with your actual job description.
5. Activate the workflow.

## 🏆 Key Architectural Feature
**Parallel dual-extraction with schema-typed merging** — two Information Extractors run simultaneously (free-text Qualifications + strict JSON Schema Personal Data), then `Merge combineAll` unifies them into a single enriched payload before summarization and scoring.

## 📝 Known Pre-Upload Fixes
- 🔴 Google Sheets mapping writes to `TELEFONO` while schema declares `PHONE` → mismatch, breaks column mapping.
- 🔴 `On form submission` references `.json.Nome` but the form field is `Name` → returns `undefined`.
- 🟡 `Upload CV` node is a dead-end (no downstream usage of the Drive URL).
- 🟡 `vote` schema is declared as `string` — consider `number` for sorting/filtering.

---
*Built by M. Issa Alahmed (Crown Castle)*