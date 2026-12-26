# Security Policy

## Supported scope

This repository deploys one public application: the FoundRy workbench, a static browser app built from `artifacts/custom-gpt-creator` and published to GitHub Pages by `.github/workflows/pages.yml`. Projects are stored in the visitor's browser. No server is deployed by that workflow; `artifacts/api-server` is source code only.

The repository also contains the shared application source in `artifacts/mockup-sandbox`, maintenance and audit scripts in `scripts/`, GitHub Actions workflows, capability packages in `capabilities/`, and contributor Agent Skills in `.agents/skills/`.

Security reports are welcome for:

- Vulnerabilities in the deployed workbench, such as script injection through imported projects or unsafe content in exported packages.
- Vulnerabilities in the repository scripts that could cause unsafe behavior when run by a maintainer or automated workflow.
- Sensitive information (credentials, tokens, personal data) accidentally committed to the repository.
- Dependency vulnerabilities that carry real risk to the workbench, scripts, or workflows.

Out of scope:

- Theoretical or speculative issues with no demonstrated impact on this repository.
- Issues in third-party tools or platforms this repository documents but does not distribute.

---

## Reporting a vulnerability

**Do not open a public GitHub Issue for security vulnerabilities.**

Report vulnerabilities through one of the following channels:

- **GitHub private vulnerability reporting:** use the "Report a vulnerability" button on the repository's Security tab on GitHub. This opens a private advisory thread visible only to maintainers.
- **Email:** if private reporting is not available, send details to the repository maintainers via the contact listed on the OKHP3 GitHub organization profile.

Include in your report:

1. A clear description of the vulnerability and its potential impact.
2. Steps to reproduce or a minimal example.
3. The affected file(s), script(s), or dependency.
4. Any suggested remediation, if you have one.

---

## Response process

1. Maintainers will acknowledge receipt within 7 days.
2. The report will be assessed and triaged within 14 days.
3. A fix or mitigation will be planned and communicated privately before any public disclosure.
4. Once a fix is merged, the reporter will be credited in the release notes unless they request anonymity.

---

## Dependency updates

GitHub Dependabot is configured (`.github/dependabot.yml`) to submit weekly pull requests for GitHub Actions, npm, and Python dependency updates. Maintainers review and merge these updates as part of regular repository hygiene.

---

## No service guarantee

The workbench is provided without an SLA or uptime guarantee. Security fixes will be made on a best-effort basis consistent with the project's volunteer maintenance model.
