# Roadmap

Planned work, not started yet. This page mirrors the [roadmap in the README](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant#roadmap).

- **v1.1 — CI/CD & AST Precision**
  - [ ] Upgrade `code_scanner` with AST / `tree-sitter` analysis for Python, JS/TS, and Go to reduce false positives.
  - [ ] Add **SARIF v2.1.0** output export to `audit_directory` for native GitHub Code Scanning integration.
  - [ ] Optional: read requirement IDs from official SAQ PDFs you download into `data/raw/` (SAQ A, A-EP, D for Merchants, D for Service Providers) for exact SAQ checklists; fall back to the approximate mapping when they are missing.
- **v1.2 — Cross-Framework Mappings & CDE Scoping**
  - [ ] Cross-map PCI DSS v4.0.1 controls to **OWASP ASVS**, **NIST 800-53**, and **ISO 27001**.
  - [ ] Add a CDE segmentation & scope analyzer for `docker-compose` and Terraform topologies.
  - [ ] Add a *Customized Approach* Controls Matrix template generator.
- **v1.3 — Remote Team Server & Registry**
  - [ ] Support **Streamable HTTP** transport with optional API key / OAuth authentication for **self-hosted, internal-only team deployments** (requiring organizations to supply their own locally extracted PCI SSC dataset).
  - [ ] Automated multi-arch Docker image publishing to `ghcr.io` on release tags.

To suggest something for the roadmap, open a [feature request](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/issues/new/choose).
