# Troubleshooting and FAQ

## Troubleshooting

| Symptom | Fix |
|---|---|
| `PCI DSS dataset not found` when the server starts | Build the dataset ([Installation](Installation) step 3), or point `PCI_DSS_DATA_PATH` at a dataset file. |
| Preflight fails the `git check-ignore` checks | Clone with git: a ZIP download has no git metadata. |
| `extract_pci.py` says the PDF is missing | The file must be named exactly `data/raw/PCI-DSS-v4_0_1.pdf`. |
| Results show `"search_mode": "lexical"` | Run `uv run python scripts/build_embeddings.py`, again after every dataset rebuild. |
| The client says the server failed to start | Use the full path to `uv` as `command`, and check the folder path in `args`. See [Connecting Clients](Connecting-Clients#tips). |
| The assistant answers from memory instead of using the tools | Add the standing instruction from [Connecting Clients](Connecting-Clients#tips). |
| `uv run pci-dss-mcp` seems to hang | It is waiting for an MCP client on stdin. Use the MCP Inspector to try it by hand. |
| Docker: `PCI_DSS_DATA_PATH is set to '/app/data/processed/...', but that file does not exist` | Mount your dataset folder: `-v /path/to/data/processed:/app/data/processed:ro`. |
| `audit_directory`: `directory_path does not exist or cannot be resolved` | Check the path. In Docker, pass the container path (`/workspace`), not the folder's path on your machine. |
| `audit_directory` refuses a path | It does not scan the filesystem root, exact system paths (`/etc`, `/usr`, `/var`, ...) or your home folder itself; subfolders such as `/var/www` are fine. Point it at a project folder. |
| `audit_directory` reports `truncated: true` | Raise `max_files` (up to 1,000) or audit subfolders separately. |

## FAQ

**Is this an official PCI SSC tool?**
No. It is an independent community project, not affiliated with, endorsed or certified by PCI Security Standards Council.

**Does it make us PCI DSS compliant, or replace a QSA?**
No. It helps developers and security teams with technical readiness. It is not an assessment, not legal or compliance advice, and no substitute for a QSA or SAQ/ROC validation.

**Why do I have to download the PDF myself?**
The standard is copyrighted. This repository never redistributes it or text taken from it, so each user builds the dataset from their own copy.

**Does anything leave my machine?**
The server makes no network calls. Your MCP client, however, sends your prompts and the tool results to its AI model, like any other tool. Results have card numbers and secrets masked, but anything you paste into the chat yourself is sent as-is, so never paste real card data or secrets.

**Which version of the standard does it cover?**
PCI DSS v4.0.1, Requirements 1-12 (249 controls). Appendix A (A1-A3) is not included.

**How reliable are the SAQ checklists?**
Approximate. SAQ-D includes every control, including the 16 that apply only to service providers, which a merchant's SAQ D does not contain; SAQ-A uses a built-in list; SAQ-A-EP is mapped by requirement family. Confirm applicability against the official SAQ and with your acquirer.

**How reliable are the scanners?**
They are pattern-based heuristics. They catch common mistakes quickly but miss issues and report false positives, so review every finding. See [Scanner Rules](Scanner-Rules) for exactly what they check.

**Which programming languages does the code scanner support?**
Its checks are language-agnostic patterns. The `language` parameter tailors the SQL-injection advice for Python, Java, JavaScript/TypeScript, Go, PHP, C# and Ruby.

**Can I run the scanners in CI?**
Not directly yet: they are exposed as MCP tools. SARIF v2.1.0 output for GitHub code scanning is planned for v1.1 on the [roadmap](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant#roadmap).
