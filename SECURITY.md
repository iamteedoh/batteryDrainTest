# Security Policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the repository's **Security** tab or go directly to
   [Report a vulnerability](https://github.com/iamteedoh/batteryDrainTest/security/advisories/new).
2. Provide the details requested below.

If private reporting is unavailable, contact the maintainer through the
[iamteedoh GitHub profile](https://github.com/iamteedoh).

## Triage expectations

This is a solo-maintained open-source project handled on a **best-effort**
basis. Valid security reports are prioritized as time permits. There is no paid
bug bounty program.

## What to include

- A clear description of the vulnerability and its potential impact
- Reproduction steps or a minimal proof of concept
- The affected release tag, commit SHA, OS/platform, and component
- A suggested remediation, if known

Never include live bearer tokens, passwords, SSH keys, kubeconfigs, private
hostnames, or unredacted personal data in a report.

## Security-sensitive areas

batteryDrainTest is a local terminal tool that intentionally stresses the CPU,
so the most sensitive surfaces are:

- Parsing of CSV log files supplied via `--plot`, which may come from
  untrusted sources
- CSV log files written to the current working directory in drain mode
- The intentional CPU-load and heat generation behavior — thermal protection
  relies entirely on OS and hardware limits
- Battery, temperature, and system metrics read through the `battery` and
  `sysinfo` crates
- The crates.io dependency tree and CI/release automation

## Supported versions

Security fixes land on `main` and ship in the next tagged release. Please test
against the latest release or `main` before reporting a vulnerability.
