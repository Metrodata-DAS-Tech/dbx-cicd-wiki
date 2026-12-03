# CI/CD learning path

Thirteen self-study and workshop modules: Git and GitLab, CI/CD, Databricks Asset Bundles, our
project template, identities, OIDC, Unity Catalog, Terraform, the model lifecycle, our pipeline
end to end, and running it day to day. Start at `index.html`.

Every page is a single static HTML file: no build step, no framework. Fonts come from Google
Fonts; without internet access the pages fall back to system fonts.

## Publishing with GitHub Pages

1. Push these files to the default branch (`main`), at the root of the repo.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, then **Save**.
3. After a minute, the site URL appears at the top of the same Settings → Pages screen.

`.nojekyll` tells GitHub to serve the files as they are.

**Who can see it:** on most GitHub plans a Pages site is public to anyone with the URL, even when
the repo is private. Restricting it to signed-in members of the organisation needs GitHub
Enterprise Cloud (Settings → Pages → Visibility: Private). Keep the content free of anything
that shouldn't be public.

## Updating

The pages are generated from the source pages kept with the project templates
(`docs/learning/` in the cookiecutter repo):

```bash
python3 docs/learning/build_site.py
```

Then copy the contents of `docs/learning/site/` over this repo and push. The build fails if a
client or platform name would end up in the site.
