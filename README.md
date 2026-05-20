# 🎬 Video Project Intake Form — Topographic Edition

A friendly, one-page intake form for student video clients, styled with a
dark, contour-mapped "topographic" brand look (deep charcoal canvas, acid-lime
accent, interactive contour-line background). It works as a **creative brief +
light statement of work** and saves every submission straight to your
**Google Sheet**.

```
intake-form/
├── index.html     ← the form / website (open it to preview)
├── Code.gs        ← Google Apps Script that saves answers to your Sheet
├── vercel.json    ← deployment config
└── README.md      ← you are here
```

✅ **Your Google Sheet URL is already connected** inside `index.html`. As long
as your Apps Script is deployed (Steps 1–2 below), submissions will be saved
automatically — no further setup needed.

---

## Step 1 — Set up the Google Sheet (one time)

1. Go to **sheets.google.com** and create a blank spreadsheet.
2. Click **Extensions → Apps Script**.
3. Delete any sample code and **paste in everything from `Code.gs`**, then Save.

## Step 2 — Deploy the script

1. In the Apps Script editor: **Deploy → New deployment**.
2. Gear ⚙️ → **Web app**. Set **Execute as: Me**, **Who has access: Anyone**.
3. Click **Deploy**, authorize access, and allow the permissions.
4. The deployed URL should match the one already in `index.html`:
   `https://script.google.com/macros/s/AKfycbz1KqCjl0tu8aEPz-XW7CJf7U1ecGEbGdaM1OYnXMELsxfgvwfrErb7eOxznKFTdRNB/exec`
   If you ever redeploy and the URL changes, update the `SCRIPT_URL` line near
   the bottom of `index.html`.

> Submit one test entry and check that a **"Responses"** tab appears in your Sheet.

## Step 3 — Deploy on Vercel

1. Go to **vercel.com** and sign in (free account is fine).
2. **Add New → Project → Deploy**, then drag the `intake-form` folder in.
3. Vercel gives you a live link like `your-form.vercel.app` — share it with clients.

(Optional: push the folder to GitHub and import it in Vercel so future edits
go live automatically.)

---

## Design notes

- **Look & feel:** dark topographic theme — charcoal background, acid-lime
  accent, contour-line motif.
- **Interactive background:** a live topographic contour map drawn on a canvas;
  the contour lines ripple toward your cursor as you move.
- **Telemetry bar:** the top progress bar fills as the client answers fields
  (STANDBY → IN PROGRESS → READY TO SEND).
- **Fonts:** Archivo (headings/body) + Martian Mono (labels & readouts).
- To recolor, edit the CSS variables in the `:root` block at the top of
  `index.html` (`--lime`, `--void`, `--cream`, etc.).

## Troubleshooting

| Problem | Fix |
|---|---|
| Form submits but Sheet is empty | Confirm the Apps Script deployment uses **Anyone** access; redeploy if needed. |
| Yellow demo banner appears | The `SCRIPT_URL` is missing/placeholder — paste your real `/exec` URL. |
| Changed `Code.gs`, nothing updates | Use **Deploy → Manage deployments → Edit → New version**. |
| Background feels heavy on old phones | It auto-simplifies on small screens and respects "reduce motion" settings. |

---

Made for student creators. Keep it simple, keep it kind. 💛
