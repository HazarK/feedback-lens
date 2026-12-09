# FeedbackLens

**A quick experiment: the AI drafts the triage of a customer comment, the PM confirms.**
Built in one evening (29 Sep 2026) to try structured LLM output with a human in the loop. Not a product; it runs locally.

## What it does

Paste one customer comment and get:

- **Theme:** billing, reporting, search, onboarding, account, performance or other
- **Type:** bug, feature request, praise, question or other
- **Severity:** critical, high, medium or low
- **Sentiment** and a **one-line summary**
- A **Needs review** flag when the comment is too vague to classify safely

The PM can correct **type** and **severity**, the two fields that decide what the team does next. The AI's original suggestion stays visible next to the correction.

## What I wanted to try

- **Fixed answers, not free text:** the model must answer in a strict JSON schema with fixed lists, so every comment lands in the same buckets.
- **Severity defined the way a PM would brief a teammate:**
  - *Critical:* a core workflow is blocked, or payment, security, privacy or data loss is involved
  - *High:* an important workflow is broken and the customer is clearly affected
  - *Medium:* real friction, but they can still use the product
  - *Low:* cosmetic issues, praise, questions or non-urgent requests
- **Human in the loop:** the model drafts, the PM decides, and the model can say when it isn't sure.
- **No invented details:** the summary must stay within the customer's own words.

## Not built

Saving results (Confirm only logs the AI and PM values to the browser console), batch upload, and connections to tools like Zendesk or Slack. The natural next step: save each correction, then measure how often the AI and the PM agree.

## Stack

Next.js · Groq (`openai/gpt-oss-20b`) with JSON schema output · Tailwind CSS

## Run it locally

You need Node.js and a [Groq](https://console.groq.com) API key.

1. `npm install`
2. Create `.env.local` with `GROQ_API_KEY=your-key`
3. `npm run dev`, then open http://localhost:3000
