# The Complete Guide

**From an empty folder to a live, high-converting website — even if you've never written a line of code.**

This guide covers the parts you do *outside* of Claude (installing a few free tools, making free accounts). Once you're set up, you'll type one command and Claude Code builds and deploys your site *with* you, explaining everything as it goes.

**What you'll end up with:** a real, conversion-optimized landing page for your business, live on your own web address (like `yourbusiness.com`), with a secure padlock — all on free tiers.

**Time:** about 1–2 hours the first time. Most of it is Claude working while you answer questions and give feedback.

---

## Step 0 — Install the basics (one time)

You need four free things. Don't worry, each is a quick install.

### 1. VS Code (where you'll work)
Download from **https://code.visualstudio.com** and install it. This is just a nice window for your project.

### 2. Node.js (lets the website run)
Download the **LTS** version from **https://nodejs.org** and install it (keep clicking "Next").
To check it worked: open VS Code → top menu **Terminal → New Terminal** → type this and press Enter:
```bash
node -v
```
If you see a number like `v20.x.x`, you're good.

### 3. Claude Code (your AI builder)
In that same terminal, install it:
```bash
npm install -g @anthropic-ai/claude-code
```
> On Mac, if it complains about permissions, put `sudo ` in front: `sudo npm install -g @anthropic-ai/claude-code`.
For the latest instructions see **https://docs.claude.com/claude-code**.

### 4. Free accounts (sign up, that's all for now)
- **GitHub** — https://github.com (stores your code online)
- **Vercel** — https://vercel.com (puts your site live; sign up *with your GitHub account* to make life easy)

That's it. You never have to do Step 0 again.

---

## Step 1 — Open the project

1. Download this folder (if you got it as a `.zip`, unzip it first).
2. In VS Code: **File → Open Folder…** and choose this folder.
3. Open the terminal: **Terminal → New Terminal**.

---

## Step 2 — Launch Claude

In the terminal, type:
```bash
claude
```
The first time, it'll ask you to sign in — follow the link it shows. Once you see the Claude prompt, you're in.

---

## Step 3 — Start the guided build

Type this and press Enter:
```
/start
```
Claude takes over from here and walks you through everything. It will:

1. **Learn about your business.** This is the most important part — a great-looking page that says the wrong thing won't sell. You can give Claude your info in whatever way is easiest:
   - **Drop a file** into the `context/` folder (a PDF, a text file, an exported Google Doc, an old brochure, a pitch deck) and tell Claude the filename, **or**
   - **Give Claude a link** to your current website or LinkedIn page and let it read that, **or**
   - **Just answer Claude's questions** out loud in the chat.
   (See `context/EXAMPLE-business-info.md` for an example of what good info looks like.)
2. **Build your page**, following real conversion principles (the knowledge is bundled in the `knowledge-base/` folder).
3. **Show you a preview** so you can react and refine.
4. **Put it live** on your domain.

---

## Step 4 — Preview your site

When Claude says the preview is ready, open your web browser and go to:
```
http://localhost:3000
```
That's your site, running on your own computer. Look it over and just tell Claude what you'd change — in plain English: *"the headline doesn't sound like me,"* *"make it feel more premium,"* *"this testimonial is wrong."* Claude edits it live. Repeat until you love it.

> `localhost:3000` is only visible to you, on your computer. Nobody else can see it yet — that's what Step 5 is for.

---

## Step 5 — Go live (Vercel) and connect your domain

When you're happy, tell Claude you're ready to deploy (or it'll offer). Claude runs the `/deploy` steps and walks you through:
1. Saving your code to **GitHub**.
2. Putting it live on **Vercel** (you get a free `your-site.vercel.app` address in about a minute).
3. **Connecting your own domain** (like `yourbusiness.com`). If you don't own one, you can buy it right inside Vercel (easiest). If you already own one, Claude tells you exactly which settings to copy at your domain provider. The secure padlock (HTTPS) is set up automatically.

DNS changes can take a few minutes to a few hours — that's normal.

---

## Changing your site later

Any time you want to update it: open this folder in VS Code, run `claude`, ask for the change, and let it commit and push. Vercel updates your live site automatically in under a minute.

---

## Troubleshooting

- **`command not found: claude`** — Node didn't finish installing, or you need a fresh terminal. Close the terminal, open a new one, and try the Step 0.3 install again.
- **`command not found: node`** — install Node.js (Step 0.2), then open a new terminal.
- **The preview page won't open** — make sure Claude's `npm run dev` is still running in the terminal; the address is `http://localhost:3000`.
- **Permission errors on install (Mac)** — add `sudo ` before the command.
- **Stuck anywhere** — just tell Claude what you see on screen. Describing the error is usually enough for it to fix it.

---

## What's in this folder

- **`GUIDE.md`** — this guide.
- **`README.md`** — the short version.
- **`CLAUDE.md`** — instructions Claude reads automatically (you don't need to touch it).
- **`.claude/commands/`** — the guided steps (`/start`, `/gather-context`, `/build`, `/deploy`).
- **`knowledge-base/`** — the landing-page principles and source material Claude uses to make your page convert.
- **`context/`** — where you put your business info (or just tell Claude in the chat).
