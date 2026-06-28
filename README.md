# High-Converting Website

**Build a real, conversion-optimized landing page for your business with Claude Code — and put it live on your own domain. No coding required.**

Most "build a website with AI" tutorials give you something that *looks* fine but doesn't *sell*. This kit is different: it bundles real landing-page conversion knowledge (the value equation, proof placement, benefit-led copy, premium design) so the page Claude builds is engineered to drive an actual business outcome — not just exist.

---

## Quick start

1. Open this folder in **VS Code**.
2. In the terminal, run:
   ```bash
   claude
   ```
3. Type:
   ```
   /start
   ```

Claude walks you through everything from there: learning your business, building the page, previewing it, and deploying it to a live domain.

**Never used a terminal?** Follow **[GUIDE.md](GUIDE.md)** — the full, plain-English, step-by-step version (including the one-time setup).

---

## What makes it convert

Inside [`knowledge-base/`](knowledge-base/) is a distilled playbook (`landing-page-principles.md`) plus the source material it's built from. Claude reads it before building, so your page follows what actually works:

- the headline sells the **benefit**, not "what we do"
- **proof early** and repeated, above the ask
- the offer engineered on the **value equation** (big outcome, high believability, low time, low effort)
- **friction/doubt reduced** right next to the call-to-action
- **premium = restraint**, not flashiness — and no generic "AI slop" look

---

## How it works

Four guided commands (start with the first; it runs the rest):

| Command | What it does |
| ------- | ------------ |
| `/start` | The single entry point — guides you through the whole journey. |
| `/gather-context` | Learns your business (paste a file, share a URL, or just answer questions). |
| `/build` | Scaffolds a Next.js + Tailwind site and builds your page section by section. |
| `/deploy` | Pushes to GitHub, deploys on Vercel, and connects your custom domain. |

The website code isn't shipped in this kit on purpose — Claude scaffolds a fresh **Next.js + Tailwind** app during `/build`, so it always matches *your* brand and stays up to date.

---

## What you need

- **VS Code**, **Node.js**, and **Claude Code** installed
- free **GitHub** and **Vercel** accounts
- (optional) a domain name

All free. Setup instructions are in **[GUIDE.md](GUIDE.md) → Step 0**.

---

## License

MIT — see [LICENSE](LICENSE). Use it, change it, share it.

The landing-page video transcripts in `knowledge-base/youtube/` are transcribed from publicly available YouTube content and belong to their respective creators; they're included here for reference and study.
