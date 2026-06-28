# /deploy

> Take the finished page from the user's computer to a live web address on a custom domain. The user is non-technical — walk them through every click, explain each step in one plain sentence, and confirm as you go. Everything here uses free tiers.

## Step 1 — Put the code on GitHub

Tell the user: "First we save your website to GitHub, a free place to store code online. Vercel (which hosts the live site) reads it from there."

- Make sure git is initialized and the work is committed:
  ```bash
  git init
  git add -A
  git commit -m "My landing page"
  ```
- Create the GitHub repo and push:
  - **If the `gh` CLI is installed:** `gh repo create <name> --public --source=. --push` (run `gh auth login` first if needed). Explain each prompt.
  - **If not:** tell the user to go to **github.com/new**, make an empty repo (no README), copy the two commands GitHub shows under "push an existing repository," and paste them in the terminal. Walk them through it.
- Confirm the code is now visible on their GitHub repo page.

## Step 2 — Deploy on Vercel

Tell the user: "Now we make it live. Vercel hosts Next.js sites for free and gives you a web address automatically."

Guide them through the web UI (it's the easiest path for non-technical users):
1. Go to **vercel.com** and **Sign up / Log in with GitHub**.
2. Click **Add New… → Project**.
3. Find their repo in the list and click **Import**.
4. Vercel auto-detects Next.js — they can leave every setting at the default. Click **Deploy**.
5. Wait ~1 minute. They'll get a live address like `your-site.vercel.app`. Open it together and celebrate — it's live on the internet.

(If they prefer the terminal: `npm i -g vercel` then `vercel` and follow the prompts. The web UI is usually friendlier.)

## Step 3 — Connect a custom domain

Tell the user: "Last step — put it on your own web address (like yourbusiness.com) instead of the vercel.app one."

In Vercel: open the project → **Settings → Domains** → type the domain → **Add**. Then one of two paths:

- **They don't own a domain yet:** they can **buy one through Vercel** right there (simplest — Vercel sets everything up automatically), or buy one at any registrar (Namecheap, GoDaddy, Cloudflare) and use the path below.
- **They already own a domain:** Vercel will show one or two **DNS records** to add at the place they bought the domain. Explain simply:
  - An **A record** points the bare domain (`yourbusiness.com`) to Vercel's servers (an IP address Vercel gives you).
  - A **CNAME record** points `www.yourbusiness.com` to Vercel (`cname.vercel-dns.com`).
  - Tell them: log in to their domain registrar → find **DNS settings** → add exactly the record(s) Vercel shows → save. Copy the values exactly.
- Tell them changes can take **a few minutes to a few hours** to take effect (DNS propagation), and that's normal. Vercel shows a green checkmark when it's connected.

**HTTPS (the padlock) is automatic** — Vercel issues the certificate for free once the domain connects. They don't do anything.

## Step 4 — Done — final checklist

Confirm with the user:
- [ ] Site loads on the `vercel.app` address.
- [ ] Custom domain shows the green "valid" checkmark in Vercel.
- [ ] The site loads at `https://yourdomain.com` with the padlock.
- [ ] The main call-to-action button goes to the right place (test the click).
- [ ] It looks right on a phone.

Tell them: "Any time you want to change the page, just open this project, run `claude`, ask for the change, and commit + push — Vercel redeploys automatically in under a minute."
