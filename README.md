# A Little Place: website

The privacy policy and support page for the A Little Place app.

- `privacy.md` and `support.md` are the words. Change the `updated` date at the top of the file when you edit one.
- `_layouts/page.html` and `style.css` are the look.
- `index.html` sends visitors to the support page.

GitHub Pages rebuilds the site a minute or so after each push to `main`.

## Custom domain (placeholder)

1. Add a file called `CNAME` holding only the domain, such as `www.example.com`.
2. At the domain's provider, add a CNAME record for `www` that points to `<username>.github.io`.
3. In the repo, open Settings > Pages, check the domain, and turn on "Enforce HTTPS".

Links between the pages are relative, so nothing else needs to change.
