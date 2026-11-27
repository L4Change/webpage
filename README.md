# L4Change website

Static project website for **L4Change – Living Lab for Lasting Lifestyle Change** (TU/e).
No build step: just `index.html`.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, e.g. `l4change`
   (or `<username>.github.io` if this should be the main site of the account/organisation).
2. Upload `index.html`, `.nojekyll` and this `README.md` to the root of the `main` branch
   (*Add file → Upload files*, or `git push`).
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<username>.github.io/l4change/`.

### Custom domain (optional)
Add a file named `CNAME` containing the domain (e.g. `l4change.nl`) and point a DNS CNAME record to `<username>.github.io`.

## Editing content
Search `index.html` for `EDIT` and for text in `[square brackets]` — those are placeholders
(team members, partners, funder, contact address, news items).
