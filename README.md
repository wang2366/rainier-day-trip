# Rainier in a Day 🏔️

A one-page itinerary site for a Portland → Mount Rainier day trip (Paradise corridor), built as a single static `index.html` — no build step, no dependencies.

## Publish on GitHub Pages

```bash
# from this folder
git init
git add index.html README.md
git commit -m "Rainier day trip itinerary"
gh repo create rainier-day-trip --public --source=. --push
gh api repos/{owner}/rainier-day-trip/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

Or without the CLI: create a new repo on github.com, drag-and-drop `index.html` into it, then
**Settings → Pages → Deploy from a branch → main / (root)**.

Your site will be live at `https://<username>.github.io/rainier-day-trip/` in a minute or two.
