# AthleteRecruit — Sports Recruiting Platform

A sports recruiting website that matches high school athletes to colleges based on sport, grades, financial qualifications/tuition, proximity — with video uploads and coach/athlete messaging.

## Features

- **Smart Matching** — Filter colleges by sport, NCAA division, max tuition, distance, and GPA requirement
- **Financial Aid Calculator** — Pell Grant, Cal Grant, athletic scholarship estimations per match
- **NCAA Eligibility Tracker** — Core course progress, GPA and test score compliance
- **Highlight Video Upload** — Upload MP4/MOV reels visible to coaches
- **Coach Messaging** — Full inbox with threaded conversations
- **Athlete Profile** — Bio, performance stats, academics, and financial info

---

## Deploy to Vercel (Recommended — free, 60 seconds)

### Option A: Vercel CLI

```bash
# Install Vercel CLI (requires Node.js)
npm install -g vercel

# Navigate to this folder
cd recruitpath

# Deploy
vercel

# Follow prompts — your site will be live at a .vercel.app URL
```

### Option B: Vercel Dashboard (no CLI needed)

1. Go to [vercel.com](https://vercel.com) and sign up (free)
2. Click **"Add New Project"**
3. Click **"Upload"** or drag this entire `recruitpath/` folder in
4. Click **Deploy**
5. Your site is live in ~30 seconds at `https://athleterecruit.vercel.app`

---

## Deploy to GitHub + Vercel (Best for ongoing updates)

1. Create a new GitHub repo at [github.com/new](https://github.com/new)
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial RecruitPath deploy"
   git remote add origin https://github.com/YOUR_USERNAME/athleterecruit.git
   git push -u origin main
   ```
3. Go to [vercel.com](https://vercel.com) → **Import Git Repository**
4. Select your repo → Deploy
5. Every `git push` auto-deploys to your live URL

---

## Other Hosting Options

| Platform | How |
|----------|-----|
| **Netlify** | Drag `recruitpath/` folder to [app.netlify.com](https://app.netlify.com/drop) |
| **GitHub Pages** | Push repo, enable Pages on `main` branch |
| **Cloudflare Pages** | Connect GitHub repo at [pages.cloudflare.com](https://pages.cloudflare.com) |

---

## Project Structure

```
recruitpath/
├── index.html      # Entire application (self-contained)
├── vercel.json     # Vercel deployment config
└── README.md       # This file
```

---

## Extending to a Full App

To add real backend features (auth, database, real video hosting), consider:

- **Auth** — Clerk.dev or Supabase Auth
- **Database** — Supabase (Postgres) or Firebase Firestore
- **Video Storage** — AWS S3 + CloudFront or Mux.com
- **Email** — Resend.com or SendGrid for coach/athlete notifications
- **Framework** — Migrate to Next.js for SSR and API routes

---

Built with AthleteRecruit — built with plain HTML, CSS, and JavaScript — zero dependencies, no build step required.

---

## Domain: AthleteRecruit.com

### Step 1 — Register the domain

Check availability and register at one of these registrars:

| Registrar | Price/yr | Link |
|-----------|----------|------|
| **Namecheap** (recommended) | ~$10–14 | namecheap.com |
| **Cloudflare Registrar** | ~$9 (at-cost) | cloudflare.com/products/registrar |
| **GoDaddy** | ~$12–20 | godaddy.com |
| **Google Domains** (via Squarespace) | ~$12 | domains.google |

Search for: `AthleteRecruit.com`
Also consider grabbing: `.net`, `.org`, `.io`, `.co` variants as brand protection.

---

### Step 2 — Connect domain to Vercel (free SSL included)

1. In your Vercel dashboard → select the **athleterecruit** project
2. Go to **Settings → Domains**
3. Click **Add Domain** → type `athleterecruit.com`
4. Vercel gives you two DNS records to add:

   | Type | Name | Value |
   |------|------|-------|
   | `A` | `@` | `76.76.21.21` |
   | `CNAME` | `www` | `cname.vercel-dns.com` |

5. Log into your registrar's DNS settings and add those two records
6. Wait 5–60 minutes for DNS propagation
7. Vercel auto-provisions a **free SSL certificate** (HTTPS) — no extra cost

After this your site will be live at:
- `https://athleterecruit.com`
- `https://www.athleterecruit.com`

---

### Step 3 — Set up branded email (optional)

Add a professional email like `hello@athleterecruit.com`:

- **Namecheap Private Email** — ~$12/yr per mailbox
- **Google Workspace** — $6/mo per user
- **Zoho Mail** — free tier available (up to 5 users)
- **Resend.com** — for transactional emails (coach notifications, etc.) — free up to 3,000 emails/mo

