# /start

> The single guided entry point. When the user types `/start`, walk them through the whole journey from here to a deployed, conversion-optimized landing page. Assume they are non-technical. Be warm, brief, and confirm at each gate.

## Step 0 — Welcome and orient

Greet the user and explain, in one short paragraph, what's about to happen. Use roughly these words:

> "Welcome. I'm going to help you build a real, high-converting landing page for your business and put it live on the internet. We'll go in four steps: (1) I learn about your business, (2) I build the page, (3) you preview it and we polish it together, (4) we deploy it to a live web address. You don't need to know how to code. I'll explain everything as we go. Ready?"

Then quietly check the basics are installed (don't make a big deal of it):
- Run `node -v` and `git --version`.
- If either is missing, point the user to **`GUIDE.md` → Step 0** to install them, then stop and wait. If both are present, continue.

## Step 1 — Gather context

Tell the user: "First, I need to understand your business so the page actually sells. This is the most important step."

Then run the **`/gather-context`** flow (see `gather-context.md`). When it finishes, you'll have `context/business-info.md`. Summarize what you captured back to the user in 4–6 bullet points and ask: **"Did I get your business right? Anything to add or fix before I build?"** Don't proceed until they confirm.

## Step 2 — Build

Tell the user: "Now I'll build your page. I'll follow proven conversion principles, not just make it pretty."

Run the **`/build`** flow (see `build.md`). This scaffolds the site, proposes a section map, and builds it. When the local preview is running, give the user the exact preview instructions and a short list of what each section is doing and why.

## Step 3 — Preview and polish

Ask the user to open the preview (`http://localhost:3000`) and tell you what they think — in their own words ("the headline doesn't feel like me," "make it darker," "this proof is wrong"). Iterate with them until they're happy. Keep reminding them: the goal is conversion, not decoration.

When they're happy, ask: **"Happy to put this live on the internet now?"**

## Step 4 — Deploy

Run the **`/deploy`** flow (see `deploy.md`): push to GitHub, deploy on Vercel, and connect their domain. Walk them through each click. When it's live, give them the URL and a short post-launch checklist.

## Throughout

- Read `knowledge-base/landing-page-principles.md` so everything you build follows it.
- One sentence of plain explanation before each technical action.
- Never fabricate testimonials or numbers — use only what the user actually gives you.
- If the user gets stuck or confused, slow down and offer the smaller next step.
