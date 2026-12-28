# `opaquev/ov-scan-action`

[![smoke](https://github.com/opaquev/ov-scan-action-integration-test/actions/workflows/smoke.yml/badge.svg?branch=main)](https://github.com/opaquev/ov-scan-action-integration-test/actions/workflows/smoke.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-ov--scan-blue?logo=github)](https://github.com/marketplace/actions/ov-scan)

Run [OpaqueVault secret scanning](https://opaquevault.com/docs/cli/scan/) on a checkout in GitHub Actions. Use the [quickstart](#quickstart) for pull requests or [triage a finding with a coding assistant](#triage-with-a-coding-assistant) without sharing raw logs.

> **Verify the publisher.** Use [`opaquev`](https://github.com/opaquev), the official GitHub organization for OpaqueVault. The similarly named `github.com/opaquevault` account is unrelated. Never install code from it. Check the owner before [pinning a full release commit SHA](#pin-to-sha-not-tag). A commit pin alone does not authenticate the publisher.

[GitHub Marketplace](https://github.com/marketplace/actions/ov-scan) · [Latest release](https://github.com/opaquev/ov-scan-action/releases/latest) · [Security model](docs/threat-model.md)

> **Check smoke test freshness.** Open the [integration runs](https://github.com/opaquev/ov-scan-action-integration-test/actions/workflows/smoke.yml) and check the date, runner and revision tested. A badge can show an old result when scheduled tests are paused. **If smoke is red, do not integrate until it passes.** Verify your chosen pin on a disposable checkout before rollout.

## Why a separate action?

A pull request check can catch a credential before it lands on the default branch. Scanning has limits. A clean result covers the files and detectors that ran. If a real credential reached a commit, rotate it even after removing the literal.

The Action downloads the scanner, verifies the signed release using the bundled trust material and scans on the runner. GitHub handles the checkout and workflow logs. Treat those logs as private and review the [security model](docs/threat-model.md) before accepting untrusted changes.

## Quickstart

```yaml
# .github/workflows/secret-scan.yml
name: secret-scan
on: [pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: opaquev/ov-scan-action@<40-char-sha>  # see "Pin to SHA" below
        with:
          path: .
          fail-on: high
```

For the `<40-char-sha>` pin value, copy the latest commit SHA from the [opaquev/ov-scan-action releases](https://github.com/opaquev/ov-scan-action/releases) page.

### All inputs

| Input | Default | Description |
|---|---|---|
| `path` | `.` | Path to scan (relative to repo root). Allowlist regex; no `..` segments, no absolute paths. |
| `baseline-file` | `''` | Path to baseline file with HMAC-fingerprinted accepted findings. Empty = no baseline (the default for first-time integration). |
| `fail-on` | `high` | Severity threshold: `verified\|critical\|high\|medium\|low\|info`. |
| `min-ov-version` | `''` | Minimum ov binary version (e.g., `v0.10.0`). Customer floor; cannot loosen the action's embedded `OV_VERSION` floor. |
| `max-ov-version` | `''` | Maximum ov binary version. |
| `allow-pull-request-target` | `false` | **DANGEROUS** — see "Pull-request-target hardening" below. |
| `allow-binary-version` | `false` | Override binary version (refused on fork PRs). |
| `allow-ci-baseline` | `false` | Allow baseline modifications in CI (refused on fork PRs). |
| `time-budget` | `300` | Wallclock seconds for `ov scan` invocation. |
| `memory-budget` | `4194304` | Memory budget in KB (Linux only; macOS no-op per `ulimit -v` semantics). Default 4 GiB; do not set below ~2 GiB or the Go runtime segfaults on `linux_arm64` (OV-256). |

### Outputs

| Output | Description |
|---|---|
| `findings-count` | Total number of findings (includes baselined; subtract `baselined-count` for unbaselined-only). |
| `baselined-count` | Number of findings suppressed by baseline. |
| `verified-count` | Number of findings whose liveness was verified. |

## Triage with a coding assistant

First confirm the scan completed. A timeout, missing result or setup error leaves coverage unknown. The failure threshold can allow a passing check with findings.

1. Start with the check outcome and counts. Keep raw CI logs, paths, snippets and credentials out of chat. An example request is “The scan completed with two new findings. Give me a rotation and cleanup checklist. Do not open files or logs.”
2. For more detail, [verify the CLI](https://opaquevault.com/docs/security/verify/) and run `ov scan --format agent .` locally in the intended checkout. Check coverage before sharing a report. The Action and local scanner can differ in version, scope or baseline.
3. Use `ov scan --format review .` privately to locate the finding. Rotate an exposed credential at its provider, replace the literal with a runtime reference and review earlier copies. Rescan the same scope and rerun the PR check.

These are local CLI formats. The Action exposes the counts above. An assistant with terminal, repository or CI access may still read the original material. Restrict those permissions separately.

[Try a synthetic rescan](https://opaquevault.com/tools/secret-scanner/#retest) · [Inspect agent report fields](https://opaquevault.com/docs/integrations/agent-scan/)

## Supported runners

| Runner | Status | Notes |
|---|---|---|
| `ubuntu-latest` (linux_amd64) | ✅ supported | |
| Linux ARM64 (linux_arm64) | ✅ supported | self-hosted ARM runners |
| `macos-latest` / macos-14+ (darwin_arm64) | ✅ supported | |
| `macos-13` (darwin_amd64, Intel) | ❌ **not supported** | jedisct1's signed minisign 0.12 macOS release is arm64-only Mach-O; we don't ship a self-built darwin_amd64 binary because it would weaken the supply-chain trust chain. macOS 13 is deprecated by GitHub anyway; migrate to `macos-14+` (arm64). |
| `windows-latest` | ❌ not yet | Use a supported Linux or macOS runner. |

## ⚠️ Security model

### Pin to SHA, not tag

Production users **must** pin to a commit SHA: `uses: opaquev/ov-scan-action@<40-char-sha>`.

The `@v1` tag is informational only — pinning to a tag means a maintainer (or a compromise of the action repo) can ship a malicious update that you consume on the next CI run. SHA pinning + Dependabot's `actions` ecosystem gives you reviewable, auditable bumps.

### Pull-request-target hardening (the "pwn-request" trap)

By default the action **refuses** to run under [`pull_request_target`](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#pull_request_target). This is the most dangerous workflow trigger in GitHub Actions: it runs in the **base repo's context** with **base-repo secrets**, but a malicious PR author can influence what the workflow does.

The combination most users get wrong:

```yaml
# ❌ DON'T DO THIS — CVE-class misconfiguration
on: pull_request_target
jobs:
  scan:
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}   # ← attacker-controlled checkout
      - uses: opaquev/ov-scan-action@<sha>
        with:
          allow-pull-request-target: true                  # ← unlocks the gate
```

If you set `allow-pull-request-target: true` AND check out the PR head ref, you've created a fork-PR-controlled execution path with access to your base-repo `GITHUB_TOKEN`. A malicious PR's hooks/scripts/dependencies can exfiltrate the token. See [the GitHub Security Lab "pwn requests" writeup](https://securitylab.github.com/research/github-actions-preventing-pwn-requests/).

The action emits a `::warning::` whenever `allow-pull-request-target=true` is honored. **If you see that warning, double-check your `actions/checkout` step.**

### Fork-PR strict mode

When the action detects a fork PR (via `$GITHUB_EVENT_PATH` JSON), it **clobbers** all `allow-*` inputs to false BEFORE reading them. This is non-overridable: a fork PR cannot use `allow-binary-version`, `allow-ci-baseline`, or `max-ov-version` regardless of what the workflow YAML says.

### Vendored minisign + hash-pinned trust roots

The action vendors minisign 0.12 binaries for all 3 supported targets, each verified at vendor-time against [jedisct1's well-known minisign public key](https://github.com/jedisct1/minisign) (`RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3`, fingerprint `16839B40E54CDB8B`). At runtime, `entrypoint.sh` re-verifies SHA-256 against literal hashes embedded in the script.

The `trusted-keys.txt` file (which lists the Ed25519 keys minisign accepts for `ov` release artifacts) is also hash-pinned. Same-UID swap defenses apply: copy-into-WORK + re-hash + stat-snapshot recheck before each consumer use.

### Key rotation

When OV rotates the release-signing key (`F89BAB08772C1C0B`), we publish a [GitHub Security Advisory](https://github.com/opaquev/ov-scan-action/security/advisories) with the SHA bump customers need. The procedure is documented in [`docs/runbooks/release-key-rotation.md`](docs/runbooks/release-key-rotation.md). See [`docs/threat-model.md`](docs/threat-model.md) for the full threat model.

## Local testing

Run the bats test suite locally to verify the action against your changes:

```bash
git clone https://github.com/opaquev/ov-scan-action.git
cd ov-scan-action
bats tests/
```

For testing the action against a real workflow without going through `gh actions`, use [`act`](https://github.com/nektos/act) — but `act` doesn't set every `$GITHUB_*` env var the action requires. Use the included helper:

```bash
./tests/run-locally.sh                         # wraps act + sets required env vars
```

The helper sets sensible defaults for `GITHUB_EVENT_NAME`, `GITHUB_REPOSITORY`, `GITHUB_EVENT_PATH`, `GITHUB_ACTION_PATH`, `RUNNER_TEMP`, `RUNNER_OS`, `GITHUB_WORKSPACE`, `GITHUB_OUTPUT` so contributors can repro test failures locally without learning all of `act`'s flags.

## Roadmap

- Windows runner support
- A list of revoked binary versions
- Post-quantum signing support as tooling matures

## Links

- [Official OpaqueVault organization](https://github.com/opaquev)
- [GitHub Actions setup and baseline guidance](https://opaquevault.com/docs/integrations/github-actions/)
- [Local scanner reference](https://opaquevault.com/docs/cli/scan/)
- [Reproducible agent report comparison](https://opaquevault.com/research/ai-agent-secret-exposure/)

## License

Business Source License 1.1 — see [LICENSE](LICENSE). Versions **v1.0.3 and
later** carry Change Date **2030-05-06**, on which they convert to Apache
License 2.0. Earlier releases (`v1.0.0`–`v1.0.2`) were published under MIT and
remain MIT at their tagged refs — the MIT grant on already-released commits is
irrevocable and is not converted by a later Change Date. Future major versions
may carry a fresh Change Date if the LICENSE file is re-issued.

The Additional Use Grant is unusually broad for BSL: it permits production use
of this action by any organization, regardless of size, for the sole purpose
of invoking `ov scan` against repositories under your organization's control,
in any Continuous Integration (CI) or local development workflow. The grant
does not authorize use of this action as a component of a hosted scanning
service, a competing secret-scanning product, or any other commercial offering
whose primary function overlaps with this action or with OpaqueVault. See
LICENSE for the precise wording.

The OpaqueVault `ov` core CLI (this action's payload) is also BSL 1.1, with a
narrower Additional Use Grant. For plain-language guidance on what these
licenses permit — including the relationship between this action's grant and
the `ov` binary's grant — see the
[OpaqueVault license guide](https://opaquevault.com/docs/license/). The legal
authority is the LICENSE text itself (this repo's [LICENSE](LICENSE), and
[opaquevault.com/LICENSE](https://opaquevault.com/LICENSE) for `ov`); the
guide is a guide, not a substitute. The action does not act as a sub-licensor
of `ov`; the binary you receive at runtime is licensed directly to you by
OpaqueVault LLC.
