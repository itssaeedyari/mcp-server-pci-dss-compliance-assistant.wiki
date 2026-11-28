# Contributing

Contributions are welcome: bug reports, new scanner rules, better requirement mappings and documentation fixes.

- **Guide:** [CONTRIBUTING.md](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/CONTRIBUTING.md) covers setup, the checks to run, how to add a scanner rule, and when to re-render the demo GIF.
- **Issues:** use the [Bug report or Feature / scanner rule request](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/issues/new/choose) forms.
- **Pull requests:** the template includes the checklist your change must pass.

## The one rule

Never add PCI SSC documents, text taken from them, real card numbers or secrets to the repository, an issue or a pull request. Refer to requirements by ID (e.g. `6.4.3`) and describe them in your own words. Tests use synthetic data only.

## Quick start for contributors

```bash
git clone https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant.git
cd mcp-server-pci-dss-compliance-assistant
uv sync --all-extras
uv run ruff check .
PCI_DSS_DATA_PATH=tests/fixtures/mock_pci_sample.json uv run pytest   # what CI runs; no PDF needed
uv run python scripts/preflight_check.py
```

## Adding a scanner rule, in short

1. Add the check in `src/pci_dss_mcp/scanners/` using `finding()`, with fixed description and remediation text. Values from the input go only in `evidence` or `location`.
2. Map it to the most specific requirement ID, with secondary IDs in `related`.
3. Add a test that triggers it and one that must not.
4. Add the rule to the [Scanner Rules](Scanner-Rules) page.
