# ci-config

Reusable GitHub Actions workflows that the owner's other repos call: `reusable-build.yml` builds
an image and pushes it to GHCR, and `secret-scan.yml` runs gitleaks and an identity gate. The repo
is public.

## Read first

- `README.md`: what each workflow does, how to call it, and why the identity pattern is a secret.
- The workflow files themselves. Their comments hold the reasons for each step.

## Plans and tickets

Plans, tickets and status live in Notion, under "Personal projects and tickets". This repo's page
is https://app.notion.com/p/41f3d21467878136a521f27e1c1002db. Find the ticket before you start.
There is no changelog in this repo.

## Checks

```sh
docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:latest -color   # ci.yml
docker run --rm -v "$PWD:/repo" -w /repo ghcr.io/gitleaks/gitleaks:latest \
  dir --config /repo/.gitleaks.toml --no-banner --redact --exit-code 1 .   # self-scan.yml
```

## Conventions

- Every caller tracks `@main`. A merge here reaches every repo's next CI run at once, including
  builds of deployed images. Keep changes small and backwards compatible with existing callers.
- Nothing here may identify the owner: no names, emails, domains, hostnames or NAS paths. Use
  `<owner>` in examples. This repo's own CI does not run the identity gate, so nothing catches
  a slip.
- Hermes may open pull requests here. Atlas's doorman leaves any change under `.github/` for the
  owner to merge (atlas `stacks/doorman.yml`, `docs/hermes-rules.md`).

## Docs

- Docs do not restate config. Name the file instead of copying inputs, defaults or counts.
- Change a doc in the same commit as the change that makes it wrong. If a Notion page describes
  what you changed, update it in the same session.
- A comment says why, never what.
