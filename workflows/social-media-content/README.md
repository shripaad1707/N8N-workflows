# Social Media Content

Turns one idea typed into a chat into finished posts for Instagram and LinkedIn, each with an image, and logs everything.

```mermaid
flowchart LR
    A[Idea typed in chat] --> B{Valid topic?}
    B -->|No| X[Explain the problem]
    B -->|Yes| C[Gemini 2.5 Flash<br/>caption, hashtags, image prompt]
    C --> D[Shape it per platform]
    D --> E[Generate the image]
    E --> F[Post: Instagram and LinkedIn]
    F --> G[(Google Sheets log)] --> H[Summary]
```

## How it works

1. An idea is typed into n8n's chat and checked (not empty, under 300 characters).
2. Gemini writes the caption, hashtags, call to action and an image prompt.
3. Code shapes the text for each platform's tone and length.
4. An image is generated from the prompt.
5. Both posts are sent on, logged to Google Sheets and summed up.

## What you need

- Google Gemini API key
- Google Sheets (OAuth)
- Images come from [Pollinations](https://pollinations.ai), which needs no key

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect Gemini and Google Sheets.
3. Pick your own sheet.
4. Put your own test address in *Post to Instagram & LinkedIn (Simulated)*.

## Before you switch it on

The export is a working demo with test settings. Change these first:

- Posting is **simulated**: the posts go to a webhook.site address so you can see them. Connect the platforms' own APIs to publish.
- The image node is called *Leonardo AI* from an earlier version. It uses Pollinations now.
- Read the posts before they go public.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
