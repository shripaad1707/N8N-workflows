# Lead Reactivation

Wakes up old leads: records them in Airtable, sends a friendly email and WhatsApp messages, and keeps the record up to date.

```mermaid
flowchart LR
    A[Webhook with a lead] --> B{Name, and an email<br/>or phone?}
    B -->|No| X[Log the error]
    B -->|Yes| C[(Airtable record)]
    C --> D[Reactivation email]
    C --> E[WhatsApp message 1]
    D --> F[Wait 2 days] --> G[WhatsApp message 2] --> H[(Update the record)]
```

## How it works

1. A webhook receives the lead.
2. It needs a name, and an email address or a phone number.
3. A record is created in Airtable.
4. An email and a first WhatsApp message go out together.
5. After a wait, a second WhatsApp message is sent and the record is updated.

## What you need

- Airtable (personal access token)
- An SMTP account
- Twilio with WhatsApp enabled

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect Airtable, SMTP and Twilio (HTTP Basic: account SID and auth token).
3. Choose your own base and table, and set `YOUR_TWILIO_ACCOUNT_SID` in both WhatsApp nodes.
4. Set your sender number and address.

## Try it

```json
{ "name": "Asha Rao", "email": "asha@example.com", "phone": "+91 90000 00000", "message": "Asked about pricing in March" }
```

## Before you switch it on

The export is a working demo with test settings. Change these first:

- The two-day wait is **switched off** in the export so the demo runs in one go. Switch it back on.
- In the second WhatsApp node, add the `whatsapp:` prefix to the number, as in the first one.
- The webhook expects a *Respond to Webhook* node. Add one, or set it to respond immediately.
- Message only people who agreed to hear from you, and use approved WhatsApp templates outside the 24-hour window.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
