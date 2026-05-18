# The Case File — *Landed on You* Murder Mystery Game

A single-file interactive murder mystery set in the world of *Landed on You* by Kailey Brown. No build step, no dependencies beyond Google Fonts via CDN.

## What this is

A static HTML game (`public/index.html`) deployed to Firebase Hosting with auto-deploy via GitHub Actions on every push to `main`.

- **Live URL:** https://case-file-game.web.app
- **Repo:** https://github.com/the1percentnation-collab/the-case-file-game

## Run locally

No server needed — just open the file:

```bash
open public/index.html
```

## Deploy

Push to `main` — GitHub Actions handles the rest automatically:

```bash
git add .
git commit -m "your message"
git push origin main
```

Check deploy status: https://github.com/the1percentnation-collab/the-case-file-game/actions

## Preview channel (share with Kailey before publishing)

Create a temporary URL that expires in 7 days:

```bash
firebase hosting:channel:deploy preview-NAME --expires 7d
```

You get a URL like `https://case-file-game--preview-NAME-xxxx.web.app`. Share it with Kailey for review, then push to main when ready.

## Email capture

Email capture POSTs to a third-party service (ConvertKit, Mailchimp, etc.) via fetch(). No server-side code in this repo — keep it static.

## Custom domain

Configured at: https://console.firebase.google.com/project/case-file-game/hosting
Target: casefile.kaileywrites.com
