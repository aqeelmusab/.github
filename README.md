# Default repository files

This repository holds the default community health files for repositories owned by [@aqeelmusab](https://github.com/aqeelmusab).

The security policy in [`SECURITY.md`](SECURITY.md) applies to repositories that do not define their own policy. Keeping it here avoids copied policies drifting across projects.

## Baseline

The lean baseline is:

- Dependabot alerts, malware alerts, grouped security updates, and automatic dependency submission
- Grouped Dependabot version updates tailored to each repository's ecosystems
- Read-only default GitHub Actions workflow permissions
- SHA-pinned third-party actions where workflows exist
- Force pushes and branch deletion blocked on `main`
- Pull requests and existing CI required only on active repositories where the gate earns its friction
- Native GitHub secret scanning, push protection, code scanning, and private vulnerability reporting where the repository visibility and account plan include them
- CI secret scanning only for private repositories where sensitive code makes it worthwhile

Project-specific controls belong in the project repository, on top of this baseline.
