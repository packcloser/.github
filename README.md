# .github

This repository is the provisioning profile for the Packcloser organization on GitHub.

It contains:

- `profile/README.md`: the organization profile page shown on https://github.com/packcloser
- `.github/ISSUE_TEMPLATE/`: shared issue templates (bug, feature request, question) and their config
- `.github/PULL_REQUEST_TEMPLATE.md`: the default pull request body
- community health files applied org-wide:
  - `CODE_OF_CONDUCT.md`: acceptable behavior
  - `CONTRIBUTING.md`: how to contribute
  - `GOVERNANCE.md`: how the org is governed
  - `SECURITY.md`: vulnerability reporting process
  - `SUPPORT.md`: defining support
- `.lint-github.yaml`: the organization's declarations, read by `limen github check -org packcloser`

These defaults apply to every repository in the organization that has none of its own.

## What is different with Packcloser

- `CONTRIBUTING.md` and `SECURITY.md` separate the software a repository packages, which is
  upstream's, from the build, the pins and the release, which are ours.
- The bug template asks whether the bug reproduces with upstream's own build.

## Working on it

This repository is [`limen`](https://github.com/farcloser/limen)-enrolled, so the interface is
the usual one:

```
just lint
just security
just fix
```

### If you ever list a private repository

`profile/README.md` currently lists only public repositories, so there is no root
`.lint-links.toml`. If a private one is ever added, mark it 🔒 in the profile *and* exclude it
in a new root `.lint-links.toml`: lychee runs unauthenticated, so the link would otherwise 404
and fail the run.

## Licence

Copyright (c) 2026 Packcloser. This repository is documentation, under the
[Creative Commons Attribution-ShareAlike 4.0 International](./LICENSE) licence: credit
Packcloser, and share what you derive from it under the same terms.
