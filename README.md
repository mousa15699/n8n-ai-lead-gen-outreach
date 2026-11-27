# 🎯 AI Lead Gen & Outreach (n8n)

An n8n workflow that turns a Google Sheet of LinkedIn leads into personalized cold outreach. It enriches each lead's profile, finds their work email, writes a tailored email and LinkedIn note with Google Gemini, sends the email, and tracks every step back in the sheet.

Built for B2B consulting outreach across the GCC and Jordan.

---

## ⚙️ How it works

| Step | Node | What it does |
|------|------|--------------|
| 1 | **Schedule Trigger** | Runs twice a week (Monday and Thursday, 9 AM) |
| 2 | **Get row(s) in sheet** | Reads every lead with status `New` from the lead tracker sheet |
| 3 | **Loop Over Items** | Processes leads one by one |
| 4 | **Apify** | Scrapes the lead's LinkedIn profile (name, title, company, website, location) |
| 5 | **Code in JavaScript** | Picks the real profile out of Apify's response and cleans it |
| 6 | **Hunter.io** | Finds the lead's work email from their name and company domain |
| 7 | **AI Agent + Gemini** | Writes an email subject, an email body and a LinkedIn note, returned as structured JSON |
| 8 | **Update row in sheet** | Saves the profile, the email and the AI copy back to the sheet (status `Processing`) |
| 9 | **If** | Email found → continue. No email → mark the lead `No Email Found` |
| 10 | **Wait → Format HTML Email → Send a message** | Waits 4 minutes between sends, adds an HTML signature, sends with Gmail |
| 11 | **Update row in sheet1** | Marks the lead `Email Sent` with the date |
| 12 | **Google Chat** | Posts a "run completed" message to the team when the loop finishes |

```mermaid
flowchart LR
    S[Schedule] --> G[Google Sheet<br/>status = New] --> L{Loop}
    L --> A[Apify<br/>LinkedIn profile] --> C[Clean data] --> H[Hunter.io<br/>email finder]
    H --> AI[Gemini AI Agent<br/>email + LinkedIn note] --> U[Update sheet]
    U --> E{Email found?}
    E -- yes --> W[Wait 4 min] --> M[Gmail send] --> U2[Mark sent] --> L
    E -- no --> N[Mark no email] --> L
    L -- done --> GC[Google Chat summary]
```

---

## ✍️ Prompt design (anti-hallucination rules)

- **No invented statistics.** The AI may cite a number only if it is given in the sheet's `Verified Stat` column. Otherwise it uses soft framing like "many COOs I talk to…".
- **Personalization comes first.** The `Context Note` column is treated as the strongest signal, and the email leads with one specific angle, not a sales pitch.
- **Two different touches.** The email and the LinkedIn note must take different angles.
- **Banned buzzwords:** leverage, synergy, cutting-edge, solutions, empower, seamlessly, game-changer.
- **Hard limits:** subject ≤ 8 words, email ≤ 130 words, LinkedIn note ≤ 60 words, and a soft ask paired with a genuine opt-out.
- **Bilingual touch:** Jordan-based leads get an Arabic greeting line at the start of the LinkedIn note.

---

## 🛠️ Import and set up

1. In n8n, go to **Workflows → Import from file** and import [`workflows/ai-lead-gen-outreach.json`](workflows/ai-lead-gen-outreach.json).
2. Replace the placeholders:
   - `YOUR_LEAD_TRACKER_SHEET_ID` in the four Google Sheets nodes
   - `YOUR_APIFY_API_TOKEN` in the **Apify** node, and set the profile URL to come from the sheet's `LinkedIn URL` column
   - `YOUR_HUNTER_API_KEY` in the **Hunter.io** node
   - `YOUR_SPACE_ID`, `YOUR_GOOGLE_CHAT_KEY` and `YOUR_GOOGLE_CHAT_TOKEN` in the **Google Chat** node
   - The signature placeholders (`YOUR_NAME`, `YOUR_COMPANY`, …) in **Format HTML Email**, and `YOUR_COMPANY` in the AI prompt
3. Attach credentials: **Google Sheets**, **Gmail** and **Google Gemini**.
4. **Test mode:** emails go to `YOUR_TEST_INBOX@example.com`. Point **Send a message** at the lead's email column only when you are ready to send for real.

**Sheet columns used:** Full Name, Title, Company, Domain, Location, LinkedIn URL, Headline, Email, Email Status, Email Subject, Email Body, LinkedIn Note, Date Added, Email Sent Date, Status, Context Note, Verified Stat.

> 💡 For production, move the Apify, Hunter.io and Google Chat keys into n8n credentials instead of keeping them in node parameters.

---

## 🧰 Stack

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=flat&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-97D700?style=flat&logo=apify&logoColor=black)
![Hunter.io](https://img.shields.io/badge/Hunter.io-FF5722?style=flat)

> **No secrets or personal data in this repo.** API keys, tokens, sheet IDs, credential IDs, contact details and lead data have all been replaced with placeholders.
