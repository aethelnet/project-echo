# Contributing to Project Echo

Thank you for your interest in **Project Echo (`Shadow Museum Provenance Atlas`)**.  
Project Echo is built for both **software developers** and **non-technical domain practitioners** (provenance researchers, museum archivists, journalists, educators, and communities of origin). Every kind of contribution helps make open provenance research more accessible and durable.

---

## Ways to Contribute

### 1. For Archivists, Curators & Provenance Researchers (No Coding Required)
- **Usability & Field Feedback**: Test the live demo ([echo.aethelburg.network](https://echo.aethelburg.network)) or local desktop build and open an issue describing friction points, missing fields, or confusing terminology.
- **Data Format Examples**: Share anonymized sample `LIDO-XML`, `CIDOC-CRM`, `CSV`, or museum export headers so our importers support real-world institutional quirks.
- **Multilingual Terminology (`DE / EN / FR`)**: Review or refine German, English, and French archival, legal (`IFG`/`FOIA`, `HLKO`), and restitution terminology.
- **Documentation & Templates**: Improve step-by-step guides for small archives or share reusable Freedom-of-Information (`IFG`) letter templates.

### 2. For Developers (Python / TypeScript / Computer Vision)
- Look for issues labeled `good first issue` or `help wanted`.
- Key areas of contribution:
  - Open archival importers/exporters (`LIDO-XML`, `CIDOC-CRM`, `CSV`, signed offline `JSON/ZIP` case bundles)
  - Cross-platform Zero-CLI packaging (Linux, macOS, Windows)
  - Accessibility (`WCAG`) and trilingual `i18n` improvements in `shadow-museum-atlas/`
  - Deterministic visual forensics improvements and regression fixtures in `backend/`

---

## Development Workflow

1. **Open or comment on an issue first** for larger features or data-model changes so we align on approach and archival semantics before writing code.
2. **Fork & branch** from `main` using a clear prefix: `feat/...`, `fix/...`, `docs/...`, `i18n/...`, or `security/...`.
3. **Keep pull requests focused** on a single coherent change.
4. **Run the verification suite locally** before opening a PR:
   ```bash
   python3 -m unittest discover tests -v
   ```
   If you modified the frontend (`shadow-museum-atlas/`), verify the production build succeeds cleanly:
   ```bash
   cd shadow-museum-atlas && npm run build
   ```
5. **Respect Human-in-the-Loop & Privacy Invariants**:
   - Project Echo must remain **100 % offline-capable** (no mandatory third-party APIs, no silent cloud telemetry, no unapproved auto-commits of visual/probabilistic matches).
   - Never commit private personal data, unredacted informant details, or copyrighted museum scans without permission.

---

## Governance & Co-Maintenance

- **Schema & Protocol Changes**: Changes affecting graph schemas, `LIDO`/`CIDOC-CRM` mappings, or offline case-bundle formats are discussed via lightweight public issues/RFCs before merging.
- **Path to Co-Maintainer**: Regular contributors across code, data standards, or community facilitation are invited to become co-maintainers with triage and release responsibilities so the project remains independent of any single individual.
- **License**: All contributions are licensed under the repository's **GNU Affero General Public License v3.0 (`AGPL-3.0`)**.

---

## Security & Sensitive Reports

Please do **not** disclose security vulnerabilities or sensitive archival privacy issues in public GitHub issues. Contact the maintainer privately via the email address listed in the repository metadata/profile so issues can be fixed responsibly before publication.
