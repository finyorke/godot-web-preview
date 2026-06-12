# GitHub Pages Multi-Version Preview

## Short answer

GitHub Pages cannot keep multiple independent live deployments for one project repository. A project repository has one Pages site, and GitHub Pages publishes from either one configured branch/folder or one GitHub Actions Pages artifact.

It can still host multiple playable versions if the published site contains multiple directories. For this repo, that means keeping the current `main` build at the site root and publishing other builds under stable paths such as:

```text
/
/versions/main/
/versions/branches/<branch-slug>/
/versions/commits/<short-sha>/
```

Each Godot Web export is self-contained, so serving an export from a subdirectory is a good fit as long as the export keeps relative file references.

## Current workflow behavior

`.github/workflows/web-preview.yml` currently does this:

- pull requests build a Web export and upload it as a GitHub Actions artifact only
- pushes to `main` upload `build/web` as the GitHub Pages artifact
- `actions/deploy-pages` publishes that artifact to the single GitHub Pages site

This is right for one live preview URL. It is not enough for simultaneous branch or commit previews because a later Pages deployment replaces the currently served site with the artifact from that run.

## Supported shape for multiple versions

Use one Pages site that includes every version that should remain live. There are two practical ways to do that.

### Option A: publish a persistent `gh-pages` branch

Configure Pages as `Deploy from a branch`, with source `gh-pages` and folder `/`.

The workflow builds the Godot export, checks out `gh-pages`, copies the new export into the target subdirectory, updates an index/catalog file, and commits the result back to `gh-pages`.

Recommended URL layout:

```text
/                         latest main build
/versions/main/           optional explicit main build
/versions/branches/demo/  branch preview
/versions/commits/8aaa58f/ commit preview
```

Pros:

- old versions persist naturally because they are committed files
- branch and commit preview URLs stay stable
- easy to inspect or manually remove old previews

Cons:

- generated Web builds live in git history
- needs a cleanup policy to avoid repository and Pages size growth
- Pages source must change from `GitHub Actions` to `Deploy from a branch`

### Option B: keep GitHub Actions Pages source, but upload the full site every time

Keep Pages configured as `GitHub Actions`, but make each deployment artifact contain both the new build and the previously retained builds. The workflow still needs persistent storage for the existing site tree, such as a separate branch that stores the generated directories.

Pros:

- keeps the official `upload-pages-artifact` / `deploy-pages` flow
- generated output can still be assembled before deployment

Cons:

- more workflow complexity than Option A
- every deployment must upload the full retained site
- concurrent branch builds need strict serialization to avoid dropping another version

## Recommended approach for this repo

If we want real simultaneous branch/commit previews, use Option A with a `gh-pages` branch.

Recommended rules:

- keep `main` at `/` so the existing Pages URL remains the current build
- publish branch previews under `/versions/branches/<branch-slug>/`
- publish commit previews under `/versions/commits/<short-sha>/`
- serialize publishing with one concurrency group such as `pages-publish`
- add a cleanup job or manual policy, for example keep only the latest 20 commit previews and delete branch previews when branches are deleted
- keep the published site below GitHub Pages limits; Godot `.wasm` and `.pck` files make this important

Do not run separate `actions/deploy-pages` deployments per branch with only that branch's `build/web` directory. That would replace the live site instead of adding a second live version.

## References

- GitHub Pages supports one project site per repository: <https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages>
- Pages publishing source is one branch/folder or a GitHub Actions workflow: <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>
- Custom Pages workflows publish a static artifact with `upload-pages-artifact` and `deploy-pages`: <https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages>
- Pages published sites may be no larger than 1 GB: <https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits>
