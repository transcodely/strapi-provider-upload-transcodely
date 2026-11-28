# Releasing

Publishing is a maintainer action. The steps below happen locally; pushing a
`v…` tag is what triggers `.github/workflows/publish.yml` (the **Publish**
workflow), and that workflow is the only thing that ever runs `npm publish`.
It runs on nothing else: no branch push, no pull request, no schedule.

## The first release is the odd one out

Trusted Publishing is configured on a **package's** settings page on npmjs.com,
and that page does not exist until the package does. So the first release cannot
use it. Publish `v0.1.0` with a token, then switch to Trusted Publishing and
delete the token. Both paths produce the same provenance attestation — it is
signed by GitHub's OIDC infrastructure, which is why `publish.yml` requests
`id-token: write` either way.

**The name is free.** `npm view strapi-provider-upload-transcodely version`
answered `E404 Not Found` on 2026-11-28. Re-run that check before claiming it; a
404 still means unclaimed, and any other answer means somebody got there first
and the package name in `package.json` has to change.

### 1. Publish v0.1.0 with a token

1. On npmjs.com: **Access Tokens → Generate New Token → Granular Access Token**.
   Give it **Read and write** package permission. The package does not exist yet,
   so it cannot be selected by name — scope the token to *all packages* owned by
   the publishing account, or to an org scope. Set the shortest expiry that covers
   the release. If the account requires two-factor authentication for writes,
   the token must be allowed to publish without an interactive one-time code
   (npm shows this as a "bypass 2FA" option on the token form), or the CI
   publish fails with `EOTP`.
2. In GitHub, on this repository: **Settings → Secrets and variables → Actions →
   New repository secret**, named `NPM_TOKEN`, value the token. Paste it into
   that form only; never into a file, a terminal or a chat.
3. `package.json` already says `0.1.0`, so the first release **skips the version
   bump**. Follow "Cutting a release" below with step 2 left out, and in step 3
   only rename the `## [Unreleased]` heading in `CHANGELOG.md` to
   `## [0.1.0] - <today's date>`. The workflow finds `NPM_TOKEN`, writes it to
   npm's config and runs `npm publish --provenance --access public`.
4. Confirm the release: `npm view strapi-provider-upload-transcodely version`
   prints `0.1.0`, and the version page on npmjs.com shows the provenance panel
   linking back to this repository and the publishing run.

### 2. Switch to Trusted Publishing, then remove the token

Do this immediately after the first successful publish, so no long-lived
credential outlives the release that needed it.

1. On npmjs.com, open the **package** page → **Settings → Publish access →
   Trusted Publishers → Add a publisher**. Choose GitHub Actions and fill in:
   repository owner `transcodely`, repository
   `strapi-provider-upload-transcodely`, workflow `publish.yml`, environment
   blank (the workflow declares no environment).
2. In GitHub, delete the `NPM_TOKEN` repository secret. The workflow's token step
   is wrapped in `if [ -n "${NPM_TOKEN:-}" ]; then … fi`, so an absent secret is
   the normal path, not a failure.
3. On npmjs.com, revoke the granular token from step 1 of the previous section.
4. Every release after that publishes over OIDC with no secret in the repository.

## Cutting a release

```bash
git switch main && git pull

# 1. Prove the gate locally, exactly as the Publish workflow runs it.
rm -rf node_modules && npm ci
npm run lint && npm run build && npm test

# 2. Bump the version. npm writes package.json and package-lock.json,
#    and --no-git-tag-version keeps tagging in step 4 where it is visible.
npm version --no-git-tag-version <patch|minor|major>

# 3. Move the [Unreleased] entries in CHANGELOG.md under a heading for the new
#    version, then commit.
git add package.json package-lock.json CHANGELOG.md
git commit -m "chore: release $(node -p "require('./package.json').version")"

# 4. Push the commit, then tag it and push the tag. The v-prefixed tag is what
#    the workflow listens for, and the workflow refuses to publish if it
#    disagrees with package.json. Push the tag by name: `--follow-tags` only
#    carries annotated tags pointing at pushed commits, and pushing by name
#    makes the trigger explicit.
git push origin main
VERSION="v$(node -p "require('./package.json').version")"
git tag -a "$VERSION" -m "$VERSION"
git push origin "$VERSION"
```

Then watch the **Publish** workflow under the repository's Actions tab, or from
a terminal: `gh run list --workflow publish.yml`. It reinstalls from the
lockfile, checks the tag against `package.json`, re-runs lint, build and tests,
and publishes with an npm provenance attestation (`npm publish` rebuilds `dist/`
from clean through the `prepack` script).

If the tag check fails (`Tag vX.Y.Z does not match package.json version …`),
nothing was published. Delete the tag (`git push origin :refs/tags/vX.Y.Z` and
`git tag -d vX.Y.Z`), fix the version, and tag again.

To see exactly what will ship before tagging: `npm pack --dry-run` lists the
tarball's files (`dist/`, `README.md`, `CHANGELOG.md`, `LICENSE.md`,
`package.json`).

## After the release (optional): the Strapi Marketplace

Listing on the Strapi Marketplace is a separate submission, made by a maintainer
once the package is on npm. It needs the npm package name, this repository's
URL and a logo. The marketplace lives at market.strapi.io; the exact submission
form's URL is not recorded in this repository, so start from that site's own
submit link rather than a bookmarked one.
