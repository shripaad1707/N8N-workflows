# Hotel Concierge Agent

Answers food orders sent to a hotel by email, using the hotel's own menu, and writes each bill to a sheet.

```mermaid
flowchart LR
    A[Guest email] --> B[Gemini agent]
    M[(Pinecone<br/>menu knowledge)] --- B
    B --> C[Build the HTML reply] --> D[Reply in the thread]
    D --> E[Gemini agent<br/>extracts the bill] --> F[(Google Sheets)]
    G[Menu changes in Drive] --> H[Download, split, embed] --> M
```

## How it works

1. Gmail is checked every minute for guest emails.
2. A Gemini agent reads the order and looks up dishes and prices in the menu stored in Pinecone.
3. The guest gets a designed reply with the order and the total, in the same thread.
4. A second agent turns the order into billing fields and adds them to Google Sheets.
5. When the menu document in Google Drive changes, it is split, embedded and stored again, so answers stay current.

## What you need

- Gmail, Google Drive and Google Sheets (OAuth)
- Google Gemini API key (chat and embeddings)
- Pinecone API key and an index

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect all the credentials.
3. Choose your own menu file, sheet and Pinecone index (namespace `Menu`).
4. Run the Drive part once to fill the index.

## Before you switch it on

The export is a working demo with test settings. Change these first:

- The demo reads the **subject line** only. Add the email body for real orders.
- One file is watched. Watch a folder instead if the hotel has several documents.
- Old menu entries stay in Pinecone when the file changes. Clear the namespace before each refresh.
- The AI works out the total. Have a person confirm it before charging anyone.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
