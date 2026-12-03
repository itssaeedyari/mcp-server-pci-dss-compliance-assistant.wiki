# Installation

You need [uv](https://docs.astral.sh/uv/), which installs Python 3.11 or newer for you if needed, and your own copy of the standard. Docker is optional. You need [git](https://git-scm.com/) only to [install from source](#install-from-source).

## 1. Download the standard

PCI SSC documents are copyrighted, so every user downloads their own copy. Open the [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/), accept the license agreement, and save:

| File | Required? | Where to find it |
|---|---|---|
| `PCI-DSS-v4_0_1.pdf` | Yes | Filter "PCI DSS", type "Standard", English PDF |
| `Prioritized-Approach-Tool-For-PCI-DSS-v4_0_1.xlsx` | Optional: cross-checks the extraction | Type "Supporting Document", Prioritized Approach Tool v4.0.1 |
| `PCI-DSS-v4-0-to-v4-0-1-Summary-of-Changes-r1.pdf` | Optional: reference only, not used by the build | Type "Standard", Summary of Changes |

## 2. Build your local dataset

```bash
uvx --from "mcp-server-pci-dss-compliance-assistant[build]" pci-dss-mcp-build ~/Downloads/PCI-DSS-v4_0_1.pdf
```

This takes about a minute. It parses the PDF on your machine, validates the result, builds the search embeddings and writes everything to your user data folder, where the server looks for it. Nothing is uploaded.

No AI model reads the PDF: a fixed parser with pinned library versions does, so the result does not depend on your assistant or model. After parsing, the build reads the PDF again with a second library and checks that every text field is in it word for word, that no table text was left out, and that every printed requirement and testing-procedure ID was extracted. If any of these fails, it stops with an error and writes no dataset; a dataset that is already there stays as it was. It accepts only PCI DSS v4.0.1 and refuses any other PDF.

| OS | User data folder |
|---|---|
| Linux | `~/.local/share/pci-dss-mcp` (or `$XDG_DATA_HOME/pci-dss-mcp`) |
| macOS | `~/Library/Application Support/pci-dss-mcp` |
| Windows | `%LOCALAPPDATA%\pci-dss-mcp` |

| Option | What it does |
|---|---|
| `--workbook path/to/Prioritized-Approach-Tool-For-PCI-DSS-v4_0_1.xlsx` | Cross-checks the extracted IDs against the Prioritized Approach workbook |
| `--no-embeddings` | Skips semantic search. Otherwise the build downloads a ~90 MB embedding model once. |
| `--out FOLDER` | Writes somewhere else. Then point `PCI_DSS_DATA_PATH` at `FOLDER/pci_dss_v4_0_1.json`. |

Expected output, shortened:

```
1/4 Extracting controls from .../PCI-DSS-v4_0_1.pdf
Extracted 280 controls from pages 42-372 -> .../pci_dss_v4_0_1.extracted.json
Verified against the PDF: 1451/1451 text fields word for word, 0 place(s) with PDF text in no field, 680/680 printed IDs extracted
2/4 Enriching
3/4 Validating
[PASS] .../pci_dss_v4_0_1.json: 280 records, 0 error(s)
4/4 Building embeddings for semantic search
Dataset ready: .../pci_dss_v4_0_1.json
```

Two parsing warnings are expected: one about a table continued on page 169, and one about a testing procedure of A2.1.1 that names no action verb. `extraction_report.md` in the same folder lists controls per requirement, the workbook cross-check, the result of the check against the PDF ("Source fidelity") and any warnings.

Always use the full package name with `uvx`: the short name `pci-dss-mcp` on PyPI belongs to an unrelated project.

## 3. Connect your client

Your MCP client starts the server with `uvx mcp-server-pci-dss-compliance-assistant`. Next: [Connecting Clients](Connecting-Clients).

Run in a terminal, the server just waits for a client on stdin (Ctrl+C to stop). Its first line on stderr says which dataset it loaded and whether search is `hybrid` or `lexical`.

## Updating

- **New version of this project:** put `mcp-server-pci-dss-compliance-assistant@latest` in your client's `args` to get each release when the client starts, or pin a version such as `@2.0.0` and change it when you upgrade. You do not need to rebuild the dataset unless the release notes say so. v2.0.0 loads a dataset built by v1.2.0 as it is. It changes what the tools return: if your code or prompts read tool results, see "Upgrading" in the [changelog](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/CHANGELOG.md).
- **New PDF:** rerun `pci-dss-mcp-build`. If the server's first line on stderr says `search: lexical` afterwards, rerun it without `--no-embeddings`.

## Docker

The image `ghcr.io/itssaeedyari/mcp-server-pci-dss-compliance-assistant` (amd64 and arm64) contains only the code: no PCI SSC documents, dataset or embedding model. Build the dataset first (step 2), then mount it read-only, along with any project you want `audit_directory` to scan:

```bash
docker run -i --rm --network none --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges \
  -v ~/.local/share/pci-dss-mcp:/app/data/processed:ro \
  -v /path/to/your/project:/workspace:ro \
  ghcr.io/itssaeedyari/mcp-server-pci-dss-compliance-assistant:latest
```

Use your platform's data folder from step 2, and pin a version tag such as `:2.0.0` instead of `:latest` if you prefer. The container runs as the non-root user `appuser`, needs no network (search loads the embedding model from the mounted folder), and reads your dataset and project from read-only mounts. Ask for `audit_directory` on `/workspace` to scan the mounted project.

## Install from source

For development, or to run an unreleased version. Run every command from the repository folder, in this order:

```bash
# 1. Get the code and install dependencies
git clone https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant.git
cd mcp-server-pci-dss-compliance-assistant
uv sync --all-extras

# 2. Check the setup. Until step 3 it warns that the PDF is missing; that is expected.
uv run python scripts/preflight_check.py

# 3. Save the files from step 1 above into data/raw/ with the exact names shown, then check again:
uv run python scripts/preflight_check.py

# 4. Build your local dataset in data/processed/ (about 20 seconds)
uv run python scripts/extract_pci.py       # parse the Requirement 1-12 and Appendix A1-A3 tables, and check the result against the PDF
uv run python scripts/enrich_pci.py        # add metadata, cross-check the workbook, write data/processed/extraction_report.md
uv run python scripts/validate_dataset.py  # check the result against the dataset schema

# 5. Optional, for semantic search: downloads a ~90 MB model once (about 30 seconds)
uv run python scripts/build_embeddings.py

# 6. Start the server
uv run pci-dss-mcp
```

The preflight check confirms your Python version, the folder layout, and that git ignores the PCI SSC files you add. Clone with git rather than downloading a ZIP: the preflight check uses git to verify the ignore rules. Step 3 should end with `0 failed, 0 warning(s)`.

A clone finds its own `data/processed/pci_dss_v4_0_1.json` first, before the user data folder. To update a clone: `git pull`, then `uv sync --all-extras`. For the client config, see [Connecting Clients](Connecting-Clients#from-a-clone).
