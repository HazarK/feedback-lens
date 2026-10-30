# FeedbackLens

Turn unstructured customer feedback into a structured product signal — with a human still in the loop.

FeedbackLens is a small Next.js app for product managers. Paste a customer comment, get a first-pass classification (theme, type, severity, sentiment, summary), then **review and correct** the parts that actually change what the team does next.

AI drafts. The PM confirms.

---

## The problem

Customer feedback arrives as tickets, emails, NPS comments, and chat logs. It is useful, but it is not a backlog.

Without a shared structure, teams do three expensive things:

1. **Re-read the same comment** in standup, Slack, and a spreadsheet.
2. **Argue about severity** because “this is broken” can mean a blocked checkout or a cosmetic nit.
3. **Lose the signal** when the original wording never becomes a theme, type, or priority anyone else can query.

The job is not “summarize feedback.” The job is **triage**: decide what this is, how urgent it is, and whether a human still needs to look.

---

## Who it is for

- PMs triaging support or research notes before they hit the backlog
- Anyone who wants a **repeatable taxonomy** instead of one-off gut calls
- Teams that want AI assistance **without treating the model as the source of truth**

It is not a support desk, analytics warehouse, or auto-ticket router. One comment in, one structured record out.

---

## What you get from each comment

| Field | Why it exists | Who can change it |
| --- | --- | --- |
| **Theme** | Groups the issue into a product area (billing, reporting, search, onboarding, account, performance, other) so patterns show up across comments | AI only (read-only in the UI) |
| **Type** | Separates *broken*, *wanted*, *positive*, *question*, and *none of the above* — these go to different owners | PM can override |
| **Severity** | Answers “do we drop everything?” with explicit definitions, not vibes | PM can override |
| **Sentiment** | Tone of the customer, independent of type (a bug can be calmly reported) | AI only (read-only in the UI) |
| **Summary** | One sentence of the actual issue. The model is instructed not to invent facts | AI only |
| **Needs review** | Flags ambiguous or under-specified feedback so it does not silently enter the pipeline | AI flags; PM still reviews |

Type and severity are editable because those two fields change **what you ship and when**. Theme, sentiment, and summary stay as the model’s proposal so the review surface stays small.

When you change type or severity, the original AI suggestion stays visible. That is deliberate: corrections are the product, not a failure of the model.

---

## Product principles

**1. Classification before storytelling.**  
A theme, type, and severity beat a long paraphrase. Teams act on buckets, not essays.

**2. Shared definitions, not model vibes.**  
Severity is defined in the prompt the same way a PM would brief a new teammate:

- **Critical** — core workflow blocked, or payment / security / privacy / data-loss
- **High** — important workflow broken and the customer is meaningfully affected
- **Medium** — real friction, but they can still use the product
- **Low** — cosmetic, praise, questions, or non-urgent requests

**3. Humans own the decision.**  
The UI is a review desk, not a scoreboard. Confirm is required. The model can mark `needs_review` when the comment is ambiguous; the PM can always disagree.

**4. Do not invent the customer.**  
The summary must stay inside the words they wrote. Hallucinated “root causes” are worse than a short, incomplete note.

**5. Scope the v1 honestly.**  
This version classifies **one comment at a time**. Confirm does **not** write to a database yet — it marks the review complete in the session and logs the AI vs human values in the browser console. That is enough to prove the workflow; it is not enough to run a research program.

---

## User flow

1. Paste customer feedback.
2. Click **Analyze feedback**.
3. Review theme, type, severity, sentiment, and summary.
4. Correct **type** and **severity** if the model missed the product meaning.
5. Confirm classification.

If the model is unsure, you will see a **Needs review** badge. Treat that as a queue signal, not a quality score.

---

## What’s in scope vs not yet

**In this repo**

- Single-comment analysis
- Structured JSON from the model (forced schema, not free prose)
- Human override of type and severity
- Explicit “needs review” flag
- Groq-hosted model via an OpenAI-compatible API

**Intentionally not built yet**

- Persistence, history, or multi-user review
- Batch upload / CSV
- Connecting Intercom, Zendesk, or Slack
- Using confirmed corrections to retrain or evaluate the model
- Auto-creating tickets or Linear issues

Those are the next product bets, not missing polish. Persistence of AI vs human labels is the highest-leverage follow-on: it turns this from a demo into a **labeled dataset** you can measure accuracy against.

---

## Stack

- [Next.js](https://nextjs.org) App Router + React
- API route at `app/api/analyze/route.ts`
- [Groq](https://groq.com) (`GROQ_API_KEY`) with structured JSON schema output
- Tailwind CSS

The classification contract lives in two places on purpose: the **system prompt** (definitions a PM would write) and the **JSON schema** (enums the API will not accept outside of). If you change the taxonomy, change both.

---

## Setup

**Requirements:** Node.js, npm, a [Groq](https://console.groq.com) API key.

```bash
git clone <your-repo-url>
cd feedback-lens
npm install