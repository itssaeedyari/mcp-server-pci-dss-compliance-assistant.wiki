# Troubleshooting and FAQ

## Troubleshooting

| Symptom | Fix |
|---|---|
| `PCI DSS dataset not found` when the server starts | Run `pci-dss-mcp-build` ([Installation](Installation#2-build-your-local-dataset) step 2), or point `PCI_DSS_DATA_PATH` at a dataset file. |
| `pci-dss-mcp-build: error: missing build dependency` | Include the `[build]` extra: `uvx --from "mcp-server-pci-dss-compliance-assistant[build]" pci-dss-mcp-build ...` |
| `uvx pci-dss-mcp` installs or runs something else | That name on PyPI belongs to an unrelated project. Use the full name: `uvx mcp-server-pci-dss-compliance-assistant`. |
| Preflight fails the `git check-ignore` checks | From source, clone with git: a ZIP download has no git metadata. |
| `pci-dss-mcp-build` says the PDF `is not PCI DSS v4.0.1` | The builder reads only PCI DSS v4.0.1, "Requirements and Testing Procedures". Download that PDF from the PCI SSC Document Library: other editions and other documents are refused. |
| `The extracted text does not match the PDF, so no dataset was written` | The build's check against the PDF failed, so it wrote nothing and left any existing dataset as it was. Check that the file is the official v4.0.1 PDF. If it is, look under "Source fidelity" and "Parsing warnings" in `extraction_report.md` and open an issue with the control IDs listed there, without any text from the standard. |
| `pci-dss-mcp-build` says the PDF does not exist | Check the path you passed. From source, `extract_pci.py` needs the file named exactly `data/raw/PCI-DSS-v4_0_1.pdf`. |
| The server's first line on stderr says `search: lexical` | Semantic search is off. Rerun `pci-dss-mcp-build` without `--no-embeddings` (from source: `scripts/build_embeddings.py`, again after every dataset rebuild). Search results no longer carry `search_mode`. |
| `search_pci_controls` returns `{"matches":[],"total":0}` | No control scored 0.45 or more, or the query was empty. Rephrase the query. To list controls, use `get_requirement_details` with a section or requirement ID, `list_periodic_tasks` or `get_post_march_2025_requirements`. |
| `search_pci_controls` returns fewer controls than before | `limit` is 3 by default. When `total` is larger than the number of matches, call again with a higher `limit` (up to 50). |
| A tool says an ID `names PCI DSS v3.2.1. This server holds PCI DSS v4.0.1 only` | The ID has the prefix of another version. Requirement numbers differ between versions, so the server refuses it. Use a v4.0.1 ID, short (`8.3.6`) or canonical (`PCI-DSS-4.0.1:8.3.6`). |
| After upgrading to v2.0.0, code or prompts that read tool results stopped working | Search returns `matches` (`id`, `title`, `score`) in place of `results`, scanners return short findings (`line`, `id`, `asvs`) unless you pass `detail=true`, and every ID has the `PCI-DSS-4.0.1:` or `ASVS-5.0.0:` prefix. See "Upgrading" in the [changelog](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/CHANGELOG.md). |
| The client says the server failed to start | Use the full path to `uvx` (or `uv`) as `command`. From source, check the folder path in `args`. See [Connecting Clients](Connecting-Clients#tips). |
| The assistant answers from memory instead of using the tools | Add the standing instruction from [Connecting Clients](Connecting-Clients#tips). |
| The server seems to hang when run in a terminal | It is waiting for an MCP client on stdin. Use the [MCP Inspector](Connecting-Clients#testing-without-a-chat-app) to try it by hand. |
| Docker: `PCI_DSS_DATA_PATH is set to '/app/data/processed/...', but that file does not exist` | Mount the folder `pci-dss-mcp-build` wrote to (or `data/processed` in a clone): `-v ~/.local/share/pci-dss-mcp:/app/data/processed:ro`. |
| Docker logs `Ignoring corrupted tree cache file ... Permission denied` | Harmless, but the dataset folder was built with v1.1.0, which left one model cache file unreadable for the container's user. Run `chmod -R a+rX` on the folder, or rerun `pci-dss-mcp-build` (v1.1.1 or later). |
| `audit_directory`: `directory_path does not exist or cannot be resolved` | Check the path. In Docker, pass the container path (`/workspace`), not the folder's path on your machine. |
| `audit_directory` refuses a path | It does not scan the filesystem root, exact system paths (`/etc`, `/usr`, `/var`, ...) or your home folder itself; subfolders such as `/var/www` are fine. Point it at a project folder. |
| `audit_directory` reports `truncated: true` | Raise `max_files` (up to 1,000) or audit subfolders separately. |

## FAQ

**Is this an official PCI SSC tool?**
No. It is an independent community project, not affiliated with, endorsed or certified by PCI Security Standards Council.

**Does it make us PCI DSS compliant, or replace a QSA?**
No. It helps developers and security teams with technical readiness. It is not an assessment, not legal or compliance advice, and no substitute for a QSA or SAQ/ROC validation.

**Why do I have to download the PDF myself?**
The standard is copyrighted. This repository, the PyPI package and the Docker image never redistribute it or text taken from it, so each user builds the dataset from their own copy.

**Does anything leave my machine?**
The server makes no network calls, and `pci-dss-mcp-build` parses your PDF locally; it downloads only the embedding model, once, unless you pass `--no-embeddings`. Your MCP client, however, sends your prompts and the tool results to its AI model, like any other tool. Results have card numbers and secrets masked, but anything you paste into the chat yourself is sent as-is, so never paste real card data or secrets.

**Which version of the standard does it cover?**
PCI DSS v4.0.1: Requirements 1-12 and Appendix A1-A3, 280 controls. A dataset built before v1.2.0 has only the 249 controls it found in Requirements 1-12; rerun `pci-dss-mcp-build` to get the rest. A dataset built by v1.2.0 loads in v2.0.0 as it is, with its embeddings.

**Why do IDs look like `PCI-DSS-4.0.1:6.4.3`?**
Every ID in a result names its standard and version, so the assistant can cite it as returned and it cannot be taken for an ID of another standard or version. You can still type the short form (`6.4.3`, `Req. 6.4.3`).

**Does the dataset depend on my assistant or AI model?**
No. No AI model reads the PDF. A fixed parser with pinned library versions does, and the build then checks every text field against the PDF with a second library. If they differ, it writes no dataset.

**Which values come from the standard, and which from the tool?**
Requirement text, customized approach objectives, applicability notes, testing procedures and guidance come from your PDF. Frequency, evidence types, components, data elements, automation potential, keywords and the SAQ mapping are the tool's estimates from keyword rules. Tool results return them under a `derived` key so they are not mistaken for PCI DSS requirements. The `frequency` label (`Annually`, `Quarterly`) only groups controls. For how often something must be done, the period in the requirement text counts, and the server tells the assistant to quote it as written.

**How reliable are the SAQ checklists?**
Approximate. SAQ-D includes every control outside Appendix A3, including the 18 that apply only to service providers, which a merchant's SAQ D does not contain; SAQ-A uses a built-in list; SAQ-A-EP is mapped by requirement family. Confirm applicability against the official SAQ and with your acquirer.

**How reliable are the scanners?**
They are pattern-based heuristics. They catch common mistakes quickly but miss issues and report false positives, so review every finding. See [Scanner Rules](Scanner-Rules) for exactly what they check.

**Which programming languages does the code scanner support?**
Its checks are language-agnostic patterns. The `language` parameter tailors the SQL-injection advice for Python, Java, JavaScript/TypeScript, Go, PHP, C# and Ruby.

**Can I run the scanners in CI?**
Not directly: they are exposed as MCP tools.

**Does it cover application security beyond PCI DSS?**
Its findings carry OWASP ASVS 5.0.0 requirement IDs. For checks such as deserialization, JWT verification or cookie flags, connect the companion OWASP ASVS security assistant; see [Working with OWASP ASVS](Working-with-OWASP-ASVS).
