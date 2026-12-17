# The Missing Piece · demo

A clickable demo of a mentoring app for The Missing Piece (TMP), built by Technically Enabled.

- **Live at:** https://tmp.thebiggercanvas.com (GitHub Pages, set by `CNAME`).
- **Everything is sample data.** Every person, message and number is made up. Nothing typed into the demo leaves the visitor's own browser.
- **One file:** `index.html` holds the whole app. It is built from the source in Technically Enabled's workspace; don't edit it by hand.
- **Sign-in is simulated** for the five sample roles (mentee, mentor, family, workshop partner, staff).
- **Developer view:** on this site it opens only after Google sign-in with Malachi's account (Firebase Authentication, project `lead-software-beta`). The allowed emails are stored as SHA-256 hashes, not written out. This keeps visitors out of the demo controls; the demo holds no private data, so there is nothing behind it to protect.
- **Kept out of search engines** (`robots.txt` and a `noindex` tag).

## Never commit

This repo is public. Never add real participants' names, contacts, messages, forms, exports or keys. `.gitignore` blocks common data and secret files (spreadsheets, CSV, JSON, databases, `.env`), but it is a safety net, not the protection. When the app holds real data, that data lives in a database with its own sign-in and access rules checked on the server, never in this repo or in the page.

## Setup steps (once)

1. Repo Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
2. Custom domain `tmp.thebiggercanvas.com`, then tick Enforce HTTPS once it is offered.
3. DNS for thebiggercanvas.com: a `CNAME` record, host `tmp`, value `mallythearchitect.github.io`.
4. Firebase console → `lead-software-beta` → Authentication → Settings → Authorized domains → add `tmp.thebiggercanvas.com`.

## Versions

- v0.2.0 (Dec 16, 2026): Round 2. Hosted version, Google sign-in for the developer view, dropdown multi-selects, icons and month colors.
- v0.1.0 (Dec 16, 2026): Round 1 prototype.
