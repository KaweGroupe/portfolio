# Guy Marie Kayijuka: portfolio

Bilingual (EN/FR) portfolio of a Microsoft 365, cloud security and infrastructure engineer, with case studies and hands-on cyber labs.

One static page (`index.html`), no build step. All lab data is fictional.

## Security checks

[![Security checks](https://github.com/KaweGroupe/portfolio/actions/workflows/security.yml/badge.svg)](https://github.com/KaweGroupe/portfolio/actions/workflows/security.yml)

These run on every push and pull request, and once a week:

- **Gitleaks** scans the full history for leaked secrets.
- **CodeQL** looks for risky code in the page's JavaScript and in the workflow itself.
- **Dependabot** proposes updates to the actions once a month.

Actions are pinned to exact commits, the Gitleaks download is checksum-verified, and each job gets only the permissions it needs. The one allowed finding is the contact form's Web3Forms access key, which is public by design (see `.gitleaks.toml`).
