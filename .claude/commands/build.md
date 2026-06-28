# /build

> Build the landing page. Read the context and the principles first, scaffold a fresh Next.js app, propose a section map, then build section by section — always optimizing for conversion. Run a local preview so the user can see it.

## Step 1 — Read before you build

1. Read everything in `context/` (especially `context/business-info.md`). If it doesn't exist, run `/gather-context` first.
2. Read `knowledge-base/landing-page-principles.md` in full. Skim the HIGH-priority transcripts in `knowledge-base/youtube/` if you need depth on a specific point (proof placement, the value equation, premium design).

## Step 2 — Scaffold the app (only if not already present)

Tell the user: "I'm going to set up the website project now. This takes a minute."

- If there's no app yet, scaffold one with Next.js + TypeScript + Tailwind, e.g.:
  ```bash
  npx create-next-app@latest site --typescript --tailwind --app --eslint --use-npm --no-src-dir --import-alias "@/*"
  ```
  (Adjust the folder name if the user prefers; build inside this project so it deploys cleanly.)
- Optionally add a few `shadcn/ui` primitives (button, card) if useful.
- Confirm it installs cleanly.

## Step 3 — Propose a section map

Using `landing-page-principles.md` §7 (the reusable blueprint) **adapted to this specific business**, propose the section list to the user before building. Example:

> "Here's the plan for your page: 1) Hero with your main promise, 2) a proof bar with your real numbers, 3) the problem you solve, 4) how it works in 3 steps, 5) testimonials, 6) the offer + book-a-call button, 7) FAQ, 8) final CTA. Sound right? Want to add or drop anything?"

Adjust to the business (a SaaS trial page, a high-ticket service page, and a course page differ). Keep "how it works" to 3 steps. Confirm before building.

## Step 4 — Build section by section

Build each section applying the rules:
- **Hero:** benefit/dream-outcome headline, one-line "so that" subhead with an effort-reducer, one trust signal, the primary CTA, one strong visual. No "what we do" explainer.
- **Proof early and repeated** — real numbers/logos/testimonials only, pulled from `business-info.md`. Never invent proof.
- **Problem → agitate → solve** in the user's real words.
- **How it works:** exactly 3 steps, leading with how easy it is for them.
- **Offer/CTA:** value-equation framing; put a FUD-reducer (reassurance / no-commitment / guarantee) right next to the button.
- **FAQ:** answer the real objections.
- Wire the CTA to the real destination from `business-info.md` (Calendly, checkout, form, mailto).

**Design:** set up a small design system first — one deliberate type pairing, one accent color, consistent spacing, subtle depth. Avoid the default template look. Match the brand vibe the user described. Design mobile deliberately and check it.

## Step 5 — Preview

Run the dev server:
```bash
npm run dev
```
Then tell the user, in plain words: "Your page is now running on your own computer. Open this link in your browser to see it: **http://localhost:3000**. Tell me what you'd change — in your own words — and I'll fix it live."

Iterate on their feedback. Keep steering toward conversion (is the headline a benefit? is proof above the ask? is the CTA obvious?). When they're happy, point them to `/deploy`.

## Guardrails

- Never fabricate testimonials, metrics, logos, or client names.
- No fake scarcity or countdown timers unless genuinely true.
- If a requested change hurts conversion, build it but say so kindly and explain the tradeoff.
