# ci-config

Reusable GitHub Actions workflows shared by a fleet of small services: build an image and push it
to GHCR, and check that nothing private got committed. It holds no data and deploys nothing.

Notion page: https://app.notion.com/p/41f3d21467878136a521f27e1c1002db

## Callers track `@main`

Every caller uses these workflows at `@main`, and no tags are published. A merge here reaches
every calling repo's next CI run at once, including the builds of images that get deployed.
Treat a change here as a change to all of them.

Public so that private repositories can call it without the per-repo "Accessible from
repositories owned by …" setting.

Nothing here identifies its owner. That is deliberate and load-bearing: the identity gate below
used to hardcode an email, a personal domain and NAS path prefixes, in the workflow whose whole
job was keeping exactly those strings out of source. That made it unpublishable. It now takes the
pattern as a secret from the caller.

## Test

`.github/workflows/ci.yml` runs actionlint on every pull request and every push to `main`:

```sh
docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:latest -color
```

`.github/workflows/self-scan.yml` runs gitleaks on this repo. It skips the identity gate on
purpose; the file says why.

## `reusable-build.yml`

Builds a Docker image and pushes it to GHCR as `:latest` and `:<sha>`. It does **not** deploy, so
callers hold no deploy secrets.

```yaml
jobs:
  build:
    uses: <owner>/ci-config/.github/workflows/reusable-build.yml@main
    with:
      image-name: ghcr.io/<owner>/<service>
      context: .          # optional, some repos keep the Dockerfile under ./api
    secrets: inherit
```

Fetches submodules first when the repo has a `.gitmodules`. All shared config packages are
public, so this needs no token. It also writes a `.build-version` file into the build context;
the comment above that step says why.

## `secret-scan.yml`

Two independent jobs.

**gitleaks** runs against the caller's own `.gitleaks.toml`, so each repo can allowlist its own
false positives. Vendor this repo's `.gitleaks.toml` into the caller's root.

**identity-gate** greps the source for strings that should never be committed: an owner's email,
a personal domain, internal hostnames or filesystem paths. These are not secrets, so gitleaks
will not catch them, but they are exactly what makes a repository unpublishable later.

```yaml
jobs:
  scan:
    uses: <owner>/ci-config/.github/workflows/secret-scan.yml@main
    secrets: inherit
```

`secrets: inherit` passes `IDENTITY_PATTERN`, an extended regex of those strings, set per
repository. The workflow's inputs say which files the gate reads and how to widen that.

**The gate fails closed.** With no pattern, `grep -E ''` matches every line, so the alternative to
erroring is a check that reports green while examining nothing.

## Why the pattern is a secret and not an input

A workflow input would be simpler, and would put the identity into every calling repository's
YAML, and its git history, permanently. Since the reason to care about any of this is being able
to open-source a repo later, and history is the part that is hard to clean, that would defeat the
purpose. As a secret it lives once per repository and in no file at all.
