# Roadmap

Planned work, with items already shipped checked off. This page mirrors the [roadmap in the README](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant#roadmap).

- **v1.1 — Packaging & OWASP ASVS (released)**
  - [x] Cross-map PCI DSS v4.0.1 controls to **OWASP ASVS** (findings carry ASVS IDs; the mapping lives in the companion [OWASP ASVS security assistant](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant)).
  - [x] Automated multi-arch Docker image publishing to `ghcr.io` on release tags, with PyPI and MCP Registry publishing.
  - [x] Package the dataset builder as `pci-dss-mcp-build`, so the server runs with `uvx` without cloning the repository.
- **v1.2 — CI/CD & AST Precision**
  - [ ] Upgrade `code_scanner` with AST / `tree-sitter` analysis for Python, JS/TS, and Go to reduce false positives.
  - [ ] Add **SARIF v2.1.0** output export to `audit_directory` for native GitHub Code Scanning integration.
  - [ ] Optional: read requirement IDs from official SAQ PDFs you download into `data/raw/` (SAQ A, A-EP, D for Merchants, D for Service Providers) for exact SAQ checklists; fall back to the approximate mapping when they are missing.
- **v1.3 — Cross-Framework Mappings & CDE Scoping**
  - [ ] Cross-map PCI DSS v4.0.1 controls to **NIST 800-53** and **ISO 27001**.
  - [ ] Add a CDE segmentation & scope analyzer for `docker-compose` and Terraform topologies.
  - [ ] Add a *Customized Approach* Controls Matrix template generator.
- **v1.4 — Remote Team Server**
  - [ ] Support **Streamable HTTP** transport with optional API key / OAuth authentication for **self-hosted, internal-only team deployments** (requiring organizations to supply their own locally extracted PCI SSC dataset).

To suggest something for the roadmap, open a [feature request](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/issues/new/choose).
