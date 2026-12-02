# Tredger

**Trade. Track. Know your real position.**

A simple, honest trade/bet ledger PWA — track deposits, withdrawals, wins and losses, see your real net position, and keep the full history. Light & dark themes, installable on phone (Android/iPhone), works offline.

## Stack
- Static PWA — plain HTML/CSS/JS, no build step
- **Supabase** for login/signup, forgot-password & database sync (optional — runs in local-only mode without keys)
- Deploys as a static site (Vercel / Netlify / GitHub Pages)

## Run locally
Just open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Enable login + database
See **[SETUP.md](SETUP.md)** — create a Supabase project, run the SQL, paste your `SB_URL` and `SB_ANON` keys into `index.html`.

## Deploy on Vercel
1. Push this repo to GitHub (done).
2. vercel.com → Add New → Project → import this repo.
3. Framework: **Other**. Deploy.
4. Put your Vercel URL into Supabase → Authentication → URL Configuration → Site URL.

## Install on phone
- **iPhone**: open the site in Safari → Share → Add to Home Screen.
- **Android**: open in Chrome → ⋮ → Install app. (Or build an APK from the deployed URL via PWABuilder.com.)

---
> Note: this app only tracks and shows your honest numbers. It does not predict or improve outcomes — betting has a built-in house edge, so the long-run expected result is a loss.
