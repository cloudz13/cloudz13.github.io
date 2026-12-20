# cloudz13.github.io

**"My website" means this repo.** When Anuj says "my website" (or "cloudz13 site"), he means only https://github.com/cloudz13/cloudz13.github.io, served live at https://cloudz13.github.io.

## Page index

`inde.html` is the directory of every HTML page in the repo root. Whenever you add, rename, or remove a root `.html` page, update the `PAGES` array in `inde.html` in the same change: `{file, title, desc, cat}` — `title` from the page's `<title>`, `desc` a one-line description, `cat` the best-fit category (current: Company, Oracle DR & Security, DevOps & IaC, Cloud Cost, Personal & Events; add a new one if none fits — categories and counts are derived automatically; give any new category an emoji and color in `CAT_META`). Never list `inde.html` itself. Keep this category list in step with `inde.html`.

## Commit and push

After any change to this repo, commit it on `main` and push to GitHub (`git push origin main`) without asking — the site deploys from `main`.

## Hidden pages

`n-7k3q9x.html` is a hidden notes page: it is `noindex` and deliberately left out of `inde.html`. Do not add it to the index.
