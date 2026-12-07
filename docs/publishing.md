# Publishing this pack

## Create the private repository
Run these PowerShell commands from this pack's root only when ready to publish. Replace `<pn-org>` with the approved organisation. Do not paste credentials into commands or files.

If the folder has not yet been committed:

```powershell
git init -b main
git add -- .
git commit -m "Prepare PN Copilot app starter pack and Pages guides" -m "Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>"
```

Once the local commit exists:

```powershell
gh auth status
$owner = '<pn-org>'
gh repo create "$owner/pn-copilot-app-starter-pack" --private --source . --remote origin
git push -u origin main
```

Confirm the authenticated account can create a private repo in that organisation. These commands create and push a repository; they do not enable Pages or deploy the kiosk.

## Enable GitHub Pages
1. **Before publishing**, confirm that PN uses GitHub Enterprise Cloud and permits private Pages sites and the workflow's actions. A private repo alone does **not** make its Pages site private.
2. In repository **Settings → Pages → Build and deployment**, choose **GitHub Actions** as the source. Do not choose branch-based publishing or a `/docs` folder source.
3. Under **GitHub Pages visibility**, choose **Private** before running the publishing workflow. Access follows repository read access, not automatic access for all organisation members. If private publishing is unavailable, stop and use the repo-only guides.
4. Check **Settings → Actions → General** permits the actions used in `.github/workflows/pages.yml`, and that any `github-pages` environment restrictions permit `main`. The workflow requests its own `contents: read`, `pages: write` and `id-token: write` permissions; do not grant blanket write permissions.
5. After setup, run the workflow manually or push to `main`. The first push may fail if Pages was not enabled yet; rerun after configuring it:

```powershell
gh workflow run pages.yml --ref main --repo "$owner/pn-copilot-app-starter-pack"
```

Every push to `main` builds **only `docs/`** with Jekyll, uploads `_site/` and deploys through the `github-pages` environment. Markdown links are rewritten by `jekyll-relative-links`; `jekyll-optional-front-matter` includes guides without YAML headers.

6. Copy the actual site URL from **Settings → Pages** after a successful deployment. Private sites have a unique hostname; do not construct the URL from the organisation name. Open the index and follow a guide link before sharing.

See GitHub's [private Pages requirements](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites) and [visibility settings](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site). Organisation policy and private Pages entitlement still need checking with the PN admin (verify).

## Optional template
In **Settings → General**, enable **Template repository** if wanted. This creates copies of the reference pack, not a working kiosk. For the hackathon, [merge selected customisations](00-bring-your-customisations.md) into the seeded kiosk repo instead of copying the whole `.github/` folder.

[Guide index](index.md)
