# Lead Capture, CRM and Follow-up

Takes a form submission from a website, stores it, confirms it to the lead, alerts the owner and follows up twice.

```mermaid
flowchart LR
    A[Website form] --> B{Name and email<br/>filled in?}
    B -->|No| X[Log the error]
    B -->|Yes| C[(Google Sheets)]
    C --> D[Confirmation to the lead]
    C --> E[Alert to the owner]
    D --> F[Wait] --> G[Follow-up 1] --> H[Wait] --> I[Follow-up 2] --> J[(Tag the lead)]
```

## How it works

1. A webhook receives the form.
2. Name and email are checked. Incomplete submissions go to an error step.
3. The lead is added to Google Sheets, or updated if the address is already there.
4. The lead gets a designed confirmation email and the owner gets an alert.
5. Two follow-ups go out after waits, and the row is tagged at the end.

## What you need

- Google Sheets (OAuth)
- An SMTP account for sending mail

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect Google Sheets and SMTP.
3. Pick your own sheet, and replace `noreply@example.com` and `owner@example.com`.
4. Point your website form at the webhook address with a JSON body.

## Try it

```json
{ "name": "Asha Rao", "email": "asha@example.com", "phone": "+91 90000 00000", "message": "Do you build websites?" }
```

## Before you switch it on

The export is a working demo with test settings. Change these first:

- The waits are set for testing: 1 minute, then 30 seconds. Change them to real days.
- The webhook is set to answer through a *Respond to Webhook* node. Add one after the sheet step, or change the webhook to respond immediately.
- Stop the follow-ups when someone replies, for example by checking the tag before each one.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
