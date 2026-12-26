# Lead Qualification Agent

Watches a Gmail inbox, decides whether each new enquiry is a hot, warm or cold lead, answers in the right tone and files the lead in Google Sheets.

![Workflow wireframe](../../assets/lead-qualification-wireframe.png)

```mermaid
flowchart LR
    A[New email in Gmail] --> B[GPT-4o mini<br/>classify and draft reply]
    B --> C{Hot, warm or cold?}
    C -->|Hot| D[Reply in the thread]
    C -->|Warm| E[Reply in the thread]
    C -->|Cold| F[Reply in the thread]
    D --> G[Agent extracts the details] --> J[(Hot leads sheet)]
    E --> H[Agent extracts the details] --> K[(Warm leads sheet)]
    F --> I[Agent extracts the details] --> L[(Cold leads sheet)]
```

## How it works

1. Gmail is checked every minute for new mail.
2. OpenAI reads the enquiry, rates the lead and writes a short, personal reply.
3. The email is answered in the same thread.
4. A second AI step pulls out name, email, phone, product, intent and rating as structured data.
5. The lead is added to the sheet for its rating, or updated if it is already there.

## What you need

- Gmail (OAuth)
- OpenAI API key
- Google Sheets (OAuth), with one sheet each for hot, warm and cold leads

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect your Gmail, OpenAI and Google Sheets credentials.
3. Pick your own three sheets in the *Append or update row* nodes.
4. Edit the instructions in *Message a model* so the replies sound like your business.

## Before you switch it on

The export is a working demo with test settings. Change these first:

- The demo reads the **subject line** only, because the test enquiries were typed there. Add the email body to the prompt for real mail.
- Replies are sent without a person checking them. To review first, swap the reply nodes for *Create draft*.
- Add a Gmail filter (a label or an address) so newsletters are not treated as leads.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
