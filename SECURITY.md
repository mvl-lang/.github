# Security Policy

This policy applies to every repository in the [mvl-lang](https://github.com/mvl-lang)
organisation that does not publish its own `SECURITY.md`. Where a repository has
its own, that file takes precedence — currently
[`mvl-lang/mvl`](https://github.com/mvl-lang/mvl/blob/main/SECURITY.md) (the
compiler) and
[`mvl-lang/benchmark`](https://github.com/mvl-lang/benchmark/blob/main/SECURITY.md)
(which contains deliberately vulnerable code).

## Project status

Read this before deciding how much to trust anything here.

- **There has been no independent security review of any code in this
  organisation.**
- The code was **written almost entirely by AI agents under human review.**
- MVL is a research language. Its compiler makes strong claims about properties
  it proves at compile time; those claims are not uniformly enforced across every
  backend yet, and the compiler's own `SECURITY.md` documents which are advisory
  today. Do not deploy MVL-generated code in a safety- or security-critical
  setting on the strength of the requirement list alone.

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest minor release of each package | ✅ |
| Any earlier release | ❌ |

There are **no security backports to older minor versions.** Fixes ship in the
next release of the affected artifact. Version numbers across the organisation
are aligned in lockstep with the specification version, so a fix may arrive as a
version bump in a component that did not itself change.

Note that a `1.x` version number on the compiler does not imply a completed
verification story — see its roadmap for what is still in progress.

## Reporting a vulnerability

**Do not open a public issue for a security report.**

**Primary:** email `abuse@schubergphilis.com` with the repository name in the
subject, e.g. `[mvl-spec] …`. Schuberg Philis is the copyright holder for this
code.

**Secondary:** GitHub private vulnerability reporting, via the **Security** tab
of the affected repository where enabled.

Please include:

- what the vulnerability is, and the impact you believe it has
- steps to reproduce, ideally a minimal case
- affected version, platform, and toolchain
- any workaround you know of
- whether you want credit, and under what name

Please **do not** include customer data, live credentials, or secrets from any
real system in a report. A redacted reproduction is more useful to us than a real
one.

## Response targets

| Stage | Target |
|-------|--------|
| Acknowledgement | 5 business days |
| Confirmation or closure | 15 business days |

Reports touching credentials, package resolution, or anything on a publish path
are handled ahead of the queue.

**These are targets, not contractual commitments.** This is a research project
without a staffed on-call rotation.

## Disclosure

We prefer coordinated disclosure. We will agree a timeline with you, credit you
unless you ask otherwise, and publish the fix with an advisory on the affected
repository. If we have gone quiet past the targets above, escalate by replying to
your own report — it is more likely to be a dropped thread than a decision.

## Scope

**In scope**, for repositories covered by this policy:

- the published packages and their release artifacts
- CI and publish workflows, including anything that could let an unauthorised
  change reach a published artifact
- documentation that would lead a reader into an insecure configuration
- credential handling anywhere in the toolchain

**Out of scope:**

- external services — GitHub, PyPI, crates.io, npm, Homebrew, Zed's extension
  registry
- upstream tooling: `rustc`, LLVM, Z3, tree-sitter, Pygments, Python
- vulnerabilities in third-party dependencies, unless our use of them is what
  creates the exposure. Report those upstream; tell us too if we should pin or
  drop the dependency.
- operator misconfiguration
- the quality or correctness of AI-generated output as such
- breaking changes between minor versions, which are expected pre-1.0 in most of
  these repositories
- scanner output with no demonstrated impact. A CVE identifier in a dependency
  tree is not by itself a report; describe the reachable path.

## Security posture of this organisation

Stated plainly so you can calibrate:

- Dependabot alerts and security updates: **enabled on every public repository.**
  Note that `benchmark` declares **no dependency manifests at all** — its
  vulnerable samples are self-contained source files, and the one that needs a
  vulnerable library expects you to supply the jar yourself. Dependabot therefore
  has nothing to analyse there; it is enabled so that a manifest added later is
  covered from the start, not because it is currently doing anything.
- Secret scanning: **enabled on every public repository.** Push protection is
  enabled everywhere except `benchmark`, which holds deliberately vulnerable code
  including injection payloads that pattern-match credential formats — it reports
  rather than blocks, because blocking pushes of intentionally suspicious content
  would defeat the repository's purpose.
- Open alerts across the organisation at the time of writing: **zero**, both secret
  scanning and Dependabot.
- Independent audit: **none**
- Signed releases: not yet; PyPI publishing uses OIDC Trusted Publishing, so no
  long-lived API token exists to steal
- Package registry for MVL packages: none. Dependencies resolve by git URL and
  tag with a SHA-256 recorded in `mvl.lock`. There is no central index to
  compromise, and equally no central revocation.
