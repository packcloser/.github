# Security

## Reporting a vulnerability

**Do not open a public issue for a security vulnerability.**

Every repository here packages another project's software, so the code you found the flaw
in is probably not ours. Which it is changes who can actually fix it, and how many people
benefit.

### If the flaw is in the upstream software

Report it **upstream first**, through their security policy. Their fix protects every user of
the software, not just the users of our package, and a package's fix is upstream's release.

Tell us as well once you have — a private advisory here is enough — so we can track it and
move the pin. If upstream is unresponsive, say so, and we will treat it as ours.

### If the flaw is in what is ours

The build scripts, the pins, a patch a package carries, the release workflow, or what a
package adds around the software (a configuration, an installer). Use GitHub private
vulnerability reporting on the affected repository:

1. Go to the **Security** tab.
2. **Report a vulnerability** — or go straight to
   `https://github.com/packcloser/<repository>/security/advisories/new`.

That opens a private advisory visible only to you and the maintainers. It keeps the report
confidential until a fix exists, and it is where the advisory — and a CVE, if one is
warranted — is published from.

If the repository has no Security tab (it should — that would be an error on our side),
report it privately against this repository,
[`packcloser/.github`](https://github.com/packcloser/.github/security/advisories/new), and
say which repository you meant.

**Not sure which it is?** Report it to us and say so. Working out whether a flaw is
upstream's or the package's is our job, not yours — never let that uncertainty turn into a
public issue.

## What to expect

An acknowledgement, and a fix on a **best-effort** basis.

There is no service-level agreement and no warranty of a timely patch — these projects are
provided as-is, see [SUPPORT.md](./SUPPORT.md). We will credit you in the advisory unless you
ask us not to.

Where the flaw is upstream's, our fix is a release built from theirs, so expect our timeline
to track the upstream one.

## Scope

In scope: the code in this organization's repositories, and what a release ships: a release
that carries a vulnerable version of the software it packages, or of a library built into
it, is ours to replace.

Out of scope: reports that consist only of an automated scanner's output with no
demonstrated impact.
