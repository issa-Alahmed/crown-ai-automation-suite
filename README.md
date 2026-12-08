# 👑 Crown AI Automation Suite

A collection of 9 production-ready, enterprise-grade AI automation workflows built with **n8n**, **LangChain**, and **OpenAI/Gemini**. 

These workflows were designed to solve real-world business problems, ranging from customer support and HR to sales and competitive intelligence. Each project demonstrates a unique architectural pattern, including Human-in-the-Loop, Stateful Memory, Multi-modal Processing, and Secure MCP Server integration.

## 📂 Project Directory

| # | Project Name | Industry | Key Feature | Tech Stack |
|---|---|---|---|---|
| 01 | [AI Customer Support](./01-ai-customer-support) | Customer Service | Human-in-the-Loop Approval | n8n, OpenAI, Gmail, LangChain |
| 02 | [Secure HR MCP Server](./02-mcp-server) | HR Tech | MCP Protocol & Data Masking | n8n, Claude Desktop, MCP |
| 03 | [RSS Content Engine](./03-rss-content-engine) | Data Pipeline | Deduplication & AI Summarization | n8n, Gemini, Google Sheets |
| 04 | [Real Estate Lead Qualifier](./04-real-estate-lead-qualifier) | Real Estate | Stateful SMS Conversation | n8n, Twilio, Postgres, GPT-4o |
| 05 | [HR CV Analyzer](./05-hr-cv-analyzer) | HR Tech | Parallel Extraction & Scoring | n8n, GPT-4o-mini, Google Drive |
| 06 | [Facebook Ad Spy](./06-facebook-ad-spy) | Marketing | Multi-modal Ad Analysis | n8n, Apify, Gemini, GPT-4o Vision |
| 07 | [Social Media Machine](./07-social-media-machine) | Content Creation | Platform-Specific Publishing | n8n, Gemini, LinkedIn, X |
| 08 | [AI Image Generator](./08-image-to-image) | Creative | Base64 to Image Pipeline | n8n, RapidAPI (Sora), Google Drive |
| 09 | [Instagram Auto-Responder](./09-instagram-responder) | Engagement | Deduplication & Auto-Reply | n8n, Upload-Post API, Google Sheets |

## 🧠 Architectural Highlights
- **Human-in-the-Loop:** (Project 01) Ensures AI never sends a customer email without human approval.
- **Stateful Memory:** (Project 04) Uses Postgres to maintain conversation context across multiple SMS executions.
- **Data Masking & Guardrails:** (Project 02) Prevents AI from accessing sensitive PII (salaries, national IDs).
- **Multi-modal Analysis:** (Project 06) Uses different models for text, image, and video analysis.
- **Double Deduplication:** (Projects 03 & 09) Uses both logic checks and database constraints to prevent duplicate data.

## 🚀 How to Use
Each folder contains:
1.  The `.json` workflow file (ready to import into n8n).
2.  A dedicated `README.md` explaining the setup, required credentials, and logic.

## 👨‍💻 Author
**M. Issa Alahmed** | Founder of [Crown Castle] https://crown-castle-tau.vercel.app/index.html
*Full-Stack Developer & AI Automation Engineer*