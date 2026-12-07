# Publishing this pack

This reference repository and its Pages site are intentionally **public**. The private-repository commands below are a safe starting point for an organisation copy, not a requirement to change this repository back to private.

## Create a repository copy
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
gh repo create "$owner/copilot-app-starter-pack" --private --source . --remote origin
git push -u origin main
```

Confirm the authenticated account can create a private repo in that organisation. These commands create and push a repository; they do not enable Pages or deploy the kiosk.

## Enable public GitHub Pages
1. **Before publishing**, confirm that all repository content and published guides are approved for public access. GitHub Free supports Pages from public repositories; never change a private repo to public without the owner's approval.
2. In repository **Settings → Pages → Build and deployment**, choose **GitHub Actions** as the source. Do not choose branch-based publishing or a `/docs` folder source.
3. Check **Settings → Actions → General** permits the actions used in `.github/workflows/pages.yml`, and that any `github-pages` environment restrictions permit `main`. The workflow requests its own `contents: read`, `pages: write` and `id-token: write` permissions; do not grant blanket write permissions.
4. After setup, run the workflow manually or push to `main`. The first push may fail if Pages was not enabled yet; rerun after configuring it:

```powershell
gh workflow run pages.yml --ref main --repo "$owner/copilot-app-starter-pack"
```

Every push to `main` builds **only `docs/`** with Jekyll, uploads `_site/` and deploys through the `github-pages` environment. Markdown links are rewritten by `jekyll-relative-links`; `jekyll-optional-front-matter` includes guides without YAML headers.

5. Copy the actual site URL from **Settings → Pages** after a successful deployment. Open the index and follow the guide links before sharing. Presenter notes stay in the root README, outside the Pages source.

## Private organisation alternative
Private Pages requires an eligible organisation-owned repository on GitHub Enterprise Cloud. A private repo alone does **not** make its Pages site private. For a private organisation copy, choose **Private** under **GitHub Pages visibility** before running the workflow. Access follows repository read access, not automatic access for all organisation members.

Private sites have a unique hostname; copy the actual URL from **Settings → Pages** rather than constructing one. If private publishing is unavailable, keep the copy private and use the repo-only guides instead.

See GitHub's [private Pages requirements](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites) and [visibility settings](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site). Organisation policy and private Pages entitlement still need checking with the PN admin (verify).

## Optional template
In **Settings → General**, enable **Template repository** if wanted. This creates copies of the reference pack, not a working kiosk. For the hackathon, [merge selected customisations](00-bring-your-customisations.md) into the seeded kiosk repo instead of copying the whole `.github/` folder.

[Guide index](index.md)
