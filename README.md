<div align="center">

# Automation Workflows

**Six n8n workflows for small businesses, ready to import**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-111?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-1A73E8?style=flat-square&logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000?style=flat-square)
![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=flat-square&logo=airtable&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square)

</div>

Each folder holds a `workflow.json` you can import and a page with its flow diagram, setup steps and what to change before using it for real.

| Workflow | What it does | Built with |
| --- | --- | --- |
| [Lead Qualification Agent](workflows/lead-qualification-agent/) | Rates new enquiries hot, warm or cold, replies in the right tone and files each lead | Gmail, OpenAI, Google Sheets |
| [Lead Capture, CRM and Follow-up](workflows/lead-capture-follow-up/) | Stores a website enquiry, confirms it, alerts the owner and follows up twice | Webhook, Google Sheets, SMTP |
| [Lead Reactivation](workflows/lead-reactivation/) | Wakes up old leads by email and WhatsApp and keeps the record current | Webhook, Airtable, SMTP, Twilio |
| [Appointment Booking](workflows/appointment-booking/) | Saves a booking, adds it to the calendar, confirms it and sends a reminder | Webhook, Google Calendar, Gmail |
| [Social Media Content](workflows/social-media-content/) | Turns one idea into posts for Instagram and LinkedIn, with an image | Gemini, Google Sheets |
| [Hotel Concierge Agent](workflows/hotel-concierge-agent/) | Answers food orders by email from the hotel's own menu and records the bill | Gemini, Pinecone, Gmail, Drive |

## Use one

1. In n8n, go to **Workflows → Import from file** and pick the folder's `workflow.json`.
2. Add your own credentials. The files contain no keys.
3. Swap the placeholders (`YOUR_GOOGLE_SHEET_ID`, `example.com` addresses) for your own.
4. Read **Before you switch it on** in the workflow's page, test with sample data, then activate it.

## Licence

See [LICENSE](LICENSE).

---

Built by **Shripaad Koduri**, Hyderabad, India.
[Portfolio](https://shripaad-portfolio17.vercel.app) · [GitHub](https://github.com/shripaad1707) · [shripaad17@gmail.com](mailto:shripaad17@gmail.com)
