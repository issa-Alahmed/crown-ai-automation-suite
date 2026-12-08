# AI Image Generator (Sora GPT Image-to-Image)

## 🎯 Problem Solved
Generating and archiving AI images requires juggling multiple tools and losing track of prompts and outputs. This workflow turns a prompt + reference image URL into a stored, logged image in a single form submission.

## ⚙️ How it Works
Form Trigger (Prompt + Image URL) → HTTP Request (RapidAPI Sora GPT Image) → Code node (decode Base64 → binary JPG) → Upload to Google Drive → Append row (Prompt, filename, date) to Google Sheets.

## 🛠️ Tech Stack
- n8n
- RapidAPI (`sora-gpt-image` actor)
- Google Drive + Google Sheets (Service Account auth)
- Code node (Base64 → binary)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure credentials: **RapidAPI Key**, **Google Service Account** with Drive + Sheets scopes.
3. Fill in blanks: Drive `driveId` + `folderId`, Sheets `documentId`.
4. (Recommended) Add a `Form Completion` node at the end to return the image link to the user.
5. Activate the workflow.

## 🏆 Key Architectural Feature
**Robust Base64 decoding in a Code node** — strips optional `data:image/...;base64,` prefixes and outputs a clean binary buffer, making the pipeline tolerant to different upstream API response formats.

## 📝 Known Pre-Upload Fixes
- 🔴 `x-rapidapi-key: "your key"` placeholder — replace with real key.
- 🔴 Drive `driveId` + `folderId` empty. Sheets `documentId` empty.
- 🟡 Fixed output filename `output.jpg` → overwrites on each run. Use timestamped filenames: `output-{{$now.toFormat('yyyyMMdd-HHmmss')}}.jpg`.
- 🟡 `mimeType: 'image/jpeg'` hardcoded — if API returns PNG, file extension will be wrong.

---
*Built by M. Issa Alahmed (Crown Castle)*