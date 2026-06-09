# 🥗 Fresh & Nourished Kitchen — Landing Page

A clean, conversion-focused landing page for healthy recipe email capture, integrated with SendFox.

## What's Inside

| File | Purpose |
|------|---------|
| `index.html` | Landing page with SendFox email capture form |
| `public/recipe_guide.pdf` | Free PDF giveaway delivered on signup |
| `vercel.json` | Vercel deployment config + PDF download headers |

## Live URL

Deployed at: `https://YOUR-PROJECT.vercel.app`

---

## Setup: Connecting SendFox

1. Open `index.html`
2. Find this comment block (around line 160):
   ```html
   action="https://sendfox.com/form/YOUR_SENDFOX_FORM_ID/submit"
   ```
3. Replace `YOUR_SENDFOX_FORM_ID` with your SendFox form ID
4. Replace `YOUR_LIST_ID` with your SendFox list ID
5. Remove the `onsubmit="handleSubmit(event)"` attribute from the `<form>` tag
6. Commit and push — Vercel redeploys automatically

## Setup: SendFox Welcome Email (PDF Delivery)

1. In SendFox → **Automations** → **New Automation**
2. Trigger: **Subscriber joins list**
3. Action: **Send Email**
4. In the email body, add a download button linking to:
   ```
   https://YOUR-PROJECT.vercel.app/recipe_guide.pdf
   ```

## Deploying Updates

Any push to `main` branch auto-triggers a Vercel redeploy.

```bash
# Quick update workflow
git add .
git commit -m "update landing page"
git push
```

---

Built with ❤️ — Fresh & Nourished Kitchen 2026
