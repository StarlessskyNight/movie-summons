# The Movie Summons

Single-page Snoopy cinema negotiation comic. No build step, no backend.

## Deploy to Render (onrender.com)

1. Create a new GitHub/GitLab repo and push the **contents of this folder** to its root
   (so `index.html`, `assets/`, and `render.yaml` sit at the repo root).
2. On Render, choose **New + → Blueprint**. Connect that repo.
   - `render.yaml` is detected automatically; it deploys as a free static site.
3. Render gives you an `https://...onrender.com` URL. Open it and test **Share Ticket**.

Alternatively, without Git: **New + → Static Site → Upload files** isn't offered by Render,
so use the Blueprint route above.

## Edit before sharing

Open `index.html` and edit the `CONFIG` block near the bottom:

- `myName` — host name
- `friendName` — passenger name
- `theaterLocation` — venue
- `noButtonTexts` — evasive button labels

Movie genre comes from the Stage 3 selector; the date comes from the Stage 4 picker.

## Notes

- HTTPS on Render means Android's Web Share API works, so **Share Ticket** attaches the PNG directly.
- If a browser lacks Web Share API, it falls back to downloading the PNG and opening WhatsApp Web.
