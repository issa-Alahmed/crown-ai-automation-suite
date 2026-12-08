# AI Customer Support Assistant — Cloud Version

## 🎯 Problem Solved
Support teams waste hours answering repetitive inquiries scattered across product manuals, ERP data, and past tickets. This workflow drafts German-language responses in seconds while guaranteeing a human agent reviews every reply before it reaches the customer.

## ⚙️ How it Works
Gmail / Chat Trigger → AI Information Extractor (GPT-4o-mini) → Fetch Historical Tickets (Sheets) + Download Product Manual (Drive → PDF) + Query ERP (HTTP) → Chain LLM generates response (GPT-4o-mini) → IF Email / Chat → Gmail `sendAndWait` (approval) → Send to customer / return to chat.

## 🛠️ Tech Stack
- n8n (self-hosted or cloud)
- OpenAI GPT-4o-mini (via LangChain nodes)
- Gmail Trigger + Gmail sendAndWait
- Google Sheets (historical support cases)
- Google Drive (Primotech manual PDF)
- Extract from File (PDF parser)
- HTTP Request (mock ERP endpoint)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure the following credentials:
   - **Gmail OAuth2** (trigger + send + approval)
   - **OpenAI API Key** (extractor + generator)
   - **Google Sheets OAuth2** (historical cases sheet)
   - **Google Drive OAuth2** (product manual file)
3. Update the Google Sheets Document ID and Google Drive File ID in the respective nodes.
4. Set the approver email address in the `📧 Request Approval (Email)` node.
5. Activate the workflow.

## 🏆 Key Architectural Feature
**Human-in-the-loop via `Gmail sendAndWait` with double approval** — the workflow physically cannot deliver an AI-generated response to a customer until an agent clicks Approve in the email notification, eliminating hallucinated replies from reaching production.

---
*Built by M. Issa Alahmed (Crown Castle)*