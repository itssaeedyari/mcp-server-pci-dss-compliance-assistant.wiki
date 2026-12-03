# Contributing

Contributions are welcome: bug reports, new scanner rules, better requirement mappings and documentation fixes.

- **Guide:** [CONTRIBUTING.md](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/develop/CONTRIBUTING.md) covers the workflow, setup, the checks to run, how to add a scanner rule, and when to re-render the demo GIF.
- **Issues:** use the [Bug report or Feature / scanner rule request](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/issues/new/choose) forms.
- **Pull requests:** the template includes the checklist your change must pass.

## How a change gets in

The project follows gitflow: `main` holds releases and `develop` collects new work. Both branches are protected, so every change goes in through a pull request that passes CI.

1. Open an issue with one of the forms.
2. Agree on the approach in the issue and wait for a maintainer to assign it to you.
3. Fork the repository and branch from `develop`: `feature/<issue>-<short-name>` or `fix/<issue>-<short-name>`.
4. Make the change, with tests, and run the checks below.
5. Open a pull request into `develop` (never `main`) with `Closes #<issue>` in the description.
6. Answer review comments with new commits on the same branch.
7. A maintainer squash-merges it into `develop`. It reaches `main` with the next release.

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
2. Map it to the most specific requirement ID, with secondary IDs in `related`. If an OWASP ASVS 5.0.0 requirement covers the same issue, add its ID in `asvs` (e.g. `asvs=["V1.2.4"]`). Write IDs in short form: `finding()` adds the `PCI-DSS-4.0.1:` and `ASVS-5.0.0:` prefixes.
3. Add a test that triggers it and one that must not.
4. Add the rule, with its ASVS ID, to the [Scanner Rules](Scanner-Rules) page.

## Updating the demo GIF

If a change alters what the README's quick tour shows (scanner findings, tool counts, setup commands), re-render `docs/demo.gif` with `uv run python scripts/make_demo_gif.py` and commit it. It needs your local dataset and embeddings and the DejaVu Sans Mono font. The tool results in it are real calls, and it shows only IDs, severities, counts and the project's own finding text.
