# Default repository files

This repository holds the default community health files for repositories owned by [@aqeelmusab](https://github.com/aqeelmusab).

The security policy in [`SECURITY.md`](SECURITY.md) applies to repositories that do not define their own policy. Keeping it here avoids copied policies drifting across projects.

## Baseline

Repositories built on this baseline use:

- Dependabot alerts, malware alerts, grouped security updates, and automatic dependency submission
- Grouped Dependabot version updates tailored to each repository's ecosystems
- Read-only default GitHub Actions workflow permissions
- SHA-pinned third-party actions where workflows exist
- A `main` branch ruleset that requires pull requests with zero required approvals, requires existing CI checks where present, blocks force pushes and branch deletion, and keeps history linear
- Native GitHub secret scanning, push protection, code scanning, and private vulnerability reporting where the repository visibility and account plan include them
- A lightweight CI secret scan for private repositories where native secret scanning is unavailable

Project-specific controls belong in the project repository, on top of this baseline.
