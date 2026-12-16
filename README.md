# Game Hub

A minimal, English-only installable web app that lists the games in `public/games.json`.

## Games included

- STRIKELINE 2
- CS2 Mobile Battlefield
- Taha Chess
- Balloon Battle
- Green Snake

The repeated STRIKELINE link was included once. The chess card uses the main chess URL without the temporary `room=VG6EC` invitation code.

## Publish with Cloudflare Pages

Create a GitHub repository named `taha-games-hub`, upload this project, and connect it to Cloudflare Pages.

- Framework preset: None
- Build command: leave blank
- Build output directory: `public`
- Production branch: `main`

After deployment, share the public `*.pages.dev` URL. The source repository can remain private; the deployed site can still be public.

## Update the games list online

Edit `public/games.json` on GitHub and commit the change. Cloudflare Pages will redeploy from the new commit, and the installed Game Hub will fetch the updated catalog when it opens. No reinstall is needed.

Use this object format for each game:

```json
{
  "id": "my-game",
  "title": "My Game",
  "url": "https://example.workers.dev/",
  "icon": "🎮",
  "accent": "#8df2c5"
}
```

Keep each `id` unique and each URL on HTTPS. The app currently has no public management controls; only people with repository edit access can change the list.

## Install on Android

Open the deployed HTTPS URL in Chrome, open the `⋮` menu, then choose **Install app** or **Add to Home screen**.
