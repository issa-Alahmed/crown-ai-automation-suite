# Real Estate Lead Qualifier (SMS + GPT-4o + Twilio)

## 🎯 Problem Solved
Real estate leads who submit web forms often go cold because agents can't follow up fast enough. This workflow auto-texts each new lead, qualifies them conversationally with GPT-4o over SMS, and delivers a summarized transcript to the agent.

## ⚙️ How it Works
Form Trigger → Wait 10s → Twilio SMS (welcome) → Twilio Trigger (inbound SMS) → Wait → LangChain Agent (GPT-4o) with Postgres Chat Memory → IF conversation complete (`***`) → **[Yes]** Query Supabase transcript + Thank-you SMS + Summarize (GPT-4o-mini, structured output) + Log to Sheets → **[No]** Send AI reply SMS.

## 🛠️ Tech Stack
- n8n
- OpenAI GPT-4o + GPT-4o-mini
- Twilio (SMS trigger + send)
- PostgreSQL / Supabase (Chat Memory)
- Google Sheets (lead log)
- LangChain Agent + Structured Output Parser

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure credentials: **Twilio**, **OpenAI**, **PostgreSQL**, **Google Sheets OAuth2**.
3. Copy the Google Sheet template and update its ID in the Sheets node.
4. Update the Twilio `from` number and the owner/agent notification number.
5. Activate the workflow.

## 🏆 Key Architectural Feature
**Postgres Chat Memory keyed by the lead's phone number** — each incoming SMS re-triggers the workflow independently, but the memory session `sessionKey = {{ $('Twilio Trigger').item.json.data.from }}` preserves full conversation context across separate executions.

## 📝 Known Pre-Upload Fixes
- 🔴 **Critical**: Node `Send Lead to owner` sends to `$('Wait for Text Response').item.json.data.from` (= the customer), not the owner. Change `to:` to the owner's phone number before publishing.
- 🟡 Node "Wait 5 Seconds" is set to `amount: 10` — rename to "Wait 10 Seconds" or fix the amount.
- 🟡 Verify the `***` completion sentinel cannot appear in a customer's normal message.

---
*Built by M. Issa Alahmed (Crown Castle)*