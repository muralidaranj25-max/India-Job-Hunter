# 🚀 Deploy India Job Hunter in 5 Minutes
**By Muralidharan J**

---

## What's in This Folder

```
india-job-hunter/
├── index.html        ← Landing page (your marketing page)
├── app.html          ← The actual tool
├── api/
│   └── proxy.js      ← Secure backend (hides your API key)
├── vercel.json       ← Auto-deploy config
├── package.json      ← Project config
├── LAUNCH-POSTS.md   ← Ready-to-post marketing copy
└── DEPLOY.md         ← This file
```

---

## Step 1 — Create a Free Vercel Account

1. Go to **https://vercel.com**
2. Click "Sign Up" → Sign up with GitHub (easiest)
3. If you don't have GitHub: **https://github.com** → Sign up (free)

---

## Step 2 — Upload Your Project to GitHub

1. Go to **https://github.com/new**
2. Repository name: `india-job-hunter`
3. Set to **Public** (required for free Vercel hosting)
4. Click "Create repository"
5. On the next screen, click "uploading an existing file"
6. Drag and drop **all files from this folder** (including the `api` subfolder)
7. Click "Commit changes"

---

## Step 3 — Deploy to Vercel

1. Go to **https://vercel.com/new**
2. Click "Import" next to your `india-job-hunter` repo
3. Leave all settings as default
4. Click **"Deploy"**
5. Wait ~60 seconds — your site is live! 🎉

You'll get a URL like: `https://india-job-hunter.vercel.app`

---

## Step 4 — Add Your Anthropic API Key (CRITICAL)

This is what keeps your API key safe and hidden from users.

1. In Vercel dashboard → Your project → **Settings**
2. Click **"Environment Variables"** in the left menu
3. Click **"Add New"**
4. Name: `ANTHROPIC_API_KEY`
5. Value: your API key (starts with `sk-ant-...`)
   - Get one at: https://console.anthropic.com
6. Click **"Save"**
7. Go to **Deployments** tab → Click the 3 dots → **"Redeploy"**

✅ Your API key is now secure. Users cannot see it.

---

## Step 5 — Get Your API Key (if you don't have one)

1. Go to **https://console.anthropic.com**
2. Sign up / log in
3. Click "API Keys" in the left menu
4. Click "Create Key"
5. Copy the key (starts with `sk-ant-api03-...`)
6. Paste it into Vercel as shown in Step 4

> **Note:** Anthropic gives free credits to new accounts. Usage is very low cost (~₹0.05 per resume scan).

---

## Step 6 — Optional: Custom Domain

1. Buy a domain like `indiajobhunter.in` at:
   - https://www.namecheap.com (~₹800/year)
   - https://www.godaddy.com/en-in
2. In Vercel → Project → Settings → **Domains**
3. Add your domain and follow the DNS instructions (takes ~10 mins)

---

## You're Live! Now Share It

Replace `[YOUR LINK]` in `LAUNCH-POSTS.md` with your Vercel URL and start posting.

**Recommended order:**
1. WhatsApp groups (fastest reach)
2. LinkedIn post (professional credibility)
3. Reddit r/india and r/indianstartups
4. Product Hunt (global audience)

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "API key not configured" error | Complete Step 4 and redeploy |
| Word files not parsing | Chrome needs both extension + MIME in accept attr (already fixed) |
| Portals not opening | Browser may be blocking popups — allow popups for your site |
| Site not updating | Go to Vercel → Deployments → Redeploy |

---

*Built by Muralidharan J · Powered by Claude AI*
