# /gather-context

> Collect everything you need to know about the user's business to build a page that converts. Then write it up as `context/business-info.md`. Keep it light — this should take the user well under an hour. You do the structuring; they just provide raw material.

## Step 1 — Offer the three easy ways to give you context

Tell the user they can do **any** of these (or mix them):

1. **Drop a file in the `context/` folder.** Any format: a PDF, a `.txt` or `.md` file, a Word/Google Doc exported as PDF or text, a pitch deck, an old brochure. Tell them: "Save it into the `context/` folder, then tell me the filename." Then read it.
2. **Give you a URL.** Their existing website, their LinkedIn/about page, a Notion page, a sales page — anything that already describes the business. Fetch and read it.
3. **Answer a short interview** (below). Best if they have nothing written down yet.

If a `context/business-info.md` already exists, read it first and only fill the gaps.

## Step 2 — Make sure you can answer all of these

Whatever path they choose, you need enough to fill in every item. Ask follow-up questions for anything missing. Keep questions conversational, one or two at a time — don't interrogate.

- **What you sell** — the product/service in one plain sentence.
- **The dream outcome** — what does the buyer's life/business look like after this works? (Sell this, not the deliverable.)
- **Who it's for** — the specific target customer (role, industry, situation). The narrower the better.
- **The core problem** — the pain they feel before buying, in their own words.
- **Why you / why different** — what makes this the obvious choice vs. alternatives or doing nothing.
- **Proof** — real results, numbers, case studies, testimonials, client logos, credentials, press. (Collect exact quotes and exact numbers. Note who said each one.)
- **Brand voice & vibe** — how they want to sound (e.g. premium and calm, bold and punchy, friendly and warm) and any colors/look they like or hate.
- **The primary next step (CTA)** — what should a visitor *do*? (Book a call, start a trial, buy, join a waitlist, fill a form.) Where does it go (a Calendly link, a checkout URL, an email)?
- **Pricing stance** — show price on the page, or drive to a call/quote?

## Step 3 — Write it up

Synthesize everything into `context/business-info.md` using this structure (see `context/EXAMPLE-business-info.md` for the target shape):

```markdown
# Business Info

## What we sell
## Dream outcome
## Target customer
## Core problem (their words)
## Why us / differentiator
## Proof (real — use verbatim)
## Brand voice & visual vibe
## Primary CTA (and where it links)
## Pricing stance
## Anything else important
```

Use the user's **real** words and **real** numbers. If proof is thin, note it honestly — a page with one real testimonial beats a page with five invented ones.

## Step 4 — Confirm

Read the captured summary back to the user in a few bullets and ask them to confirm or correct it before you build. When confirmed, tell them you're ready for `/build` (or, if running inside `/start`, continue automatically).
