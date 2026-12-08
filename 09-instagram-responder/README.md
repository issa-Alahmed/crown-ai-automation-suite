# Auto-Reply to Instagram Comments

## 🎯 Problem Solved
Manually replying to every comment on high-traffic Instagram posts doesn't scale, and naive automation risks double-replying and burning out API quotas. This workflow auto-replies to new comments every 15 minutes while tracking every already-contacted user to prevent duplicates.

## ⚙️ How it Works
Schedule Trigger (every 15 min) → Set config (post URL, reply text, username) → Read contacted users (Sheets) → Fetch post comments (upload-post.com API) → Code: normalize long numeric IDs to strings + dedupe via Set → IF has new → POST reply → IF success → Append to Sheets / Log failure → Generate Summary.

## 🛠️ Tech Stack
- n8n
- upload-post.com API (Instagram comment proxy)
- Google Sheets (contacted users log)
- Custom JavaScript for deduplication and long-ID handling
- LangChain-free (pure Code + IF logic)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure the following credentials:
   - **HTTP Header Auth** for upload-post.com
   - **Google Sheets OAuth2**
3. Copy the Google Sheet template and update its ID in both Sheets nodes.
4. Update `postUrl` and `profileUsername` in the `Configure Post & Message` node.
5. (Recommended) Replace the `Log Failed Reply` node with a Google Sheets append to persist failures.
6. Activate the workflow.

## 🏆 Key Architectural Feature
**Custom JavaScript normalization that treats Instagram's 19+ digit comment IDs as strings, never numbers** — `String(id).trim()` plus a `Set`-based lookup prevents floating-point precision loss that would otherwise silently allow duplicate replies, and handles Google Sheets' object vs array response formats with four different detection paths.

---
*Built by M. Issa Alahmed (Crown Castle)*