# Mock Digital Public Good self-assessment

This is a course self-assessment against seven criteria, not official DPG recognition. Evidence is based on the project source and documentation; public deployment has not been independently verified.

**Project:** Stack Underflow, an open-source Q&A forum for university programming courses.
**Repository:** https://github.com/Adul23/stack-underflow

| Criterion | Status | Assessment and evidence |
|---|---|---|
| 1. Relevant to SDGs | Met | Stack Underflow supports SDG 4 (Quality Education), targets 4.3 and 4.4, by giving students a free, searchable place to share programming knowledge. Educational impact has not been measured yet; a pilot with one course is proposed in the [roadmap](roadmap.md). [README](../README.md#sdg-alignment) |
| 2. Open Source License | Met | The repository uses the MIT License, approved by the Open Source Initiative, naming Boris Dubovoy and Adil Yergazy. The reused MVP code comes from Boris Dubovoy's earlier repository, so the team holds the rights to it. Third-party dependency licenses are listed in the package files. [License](../LICENSE), [source reference](other/source_reference.md) |
| 3. Clear Ownership | Met | The project is owned by its two maintainers. Boris Dubovoy is the project manager; Adil Yergazy is the lead developer and repository maintainer. Roles and contributions are documented. [Team roles](../README.md#license-and-team-roles), [Contributing](../CONTRIBUTING.md#maintainers) |
| 4. Platform Independence | Met | Angular, Django REST Framework and PostgreSQL are open source; the app runs locally or with Docker Compose, and the API URL is configurable. Render is optional. The only external runtime resource is a Google Fonts stylesheet, which can be self-hosted. [Installation](installation.md), [deployment](other/deployment.md) |
| 5. Documentation | Met | README with screenshots, installation, user guide, architecture, API, troubleshooting, database schema and contribution guide. All documentation links were checked. [Documentation index](README.md) |
| 6. Non-Discrimination & Do No Harm | Met | The Code of Conduct prohibits discrimination, harassment and publishing private information. Reports go privately to the maintainers through GitHub's Security form or their GitHub profiles. Staff can remove harmful posts in the Django admin. [Code of Conduct](../CODE_OF_CONDUCT.md), [Security](../SECURITY.md) |
| 7. Privacy and Data Security | Partly met | Passwords are hashed, login uses JWT, secrets stay in a private `.env` file and analytics is staff-only. A private contact for privacy requests exists. Account deletion, a sign-up privacy notice and automatic analytics retention are still planned. [Privacy](../PRIVACY.md), [Security](../SECURITY.md), [Analytics](other/analytics.md) |

## Contacts

| Purpose | Channel |
|---|---|
| Bugs, questions, feature ideas | [GitHub Issues](https://github.com/Adul23/stack-underflow/issues) |
| Security or privacy reports | Repository **Security → Report a vulnerability** (private) |
| Maintainers | [@boris2289](https://github.com/boris2289) (Boris Dubovoy, project manager), [@Adul23](https://github.com/Adul23) (Adil Yergazy, lead developer) |

## Next actions

1. Add a privacy notice to registration and self-service account deletion.
2. Automate analytics retention (proposed six months).
3. Verify the public deployment end to end.
4. Run a small pilot with one course to measure whether students reuse answers.

## AI use

ChatGPT and Claude assisted with drafting, organising and checking this documentation. The maintainers reviewed the claims and evidence.
