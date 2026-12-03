# How It Works

## Architecture

```mermaid
flowchart LR
    subgraph build["Build once, on your machine: pci-dss-mcp-build"]
        pdf["Your PCI DSS v4.0.1 PDF"] --> extract["extract"] --> enrich["enrich"] --> validate["validate"]
        xlsx["Prioritized Approach .xlsx"] -. cross-check .-> enrich
        validate --> dataset[("pci_dss_v4_0_1.json")]
        dataset --> embed["embeddings<br/>(optional)"] --> vectors[("embeddings.npy<br/>+ local model")]
    end
    subgraph server["pci-dss-mcp server: read-only, offline"]
        tools["server.py<br/>11 tools, 2 resources, 2 prompts"]
        loader["data_loader.py"] --> search["search_engine.py<br/>BM25 + embeddings,<br/>one score from 0 to 1"]
        tools --> loader
        tools --> scanners["scanners/<br/>code, infra, payment page,<br/>repository"]
        tools --> security["security.py<br/>input caps, masking,<br/>untrusted tags, audit log"]
    end
    dataset --> loader
    vectors --> search
    client["MCP client"] <-- "stdio" --> tools
    client <-. "stdio, optional" .-> asvssrv["OWASP ASVS security<br/>assistant (separate server)"]
```

Nothing from the standard is in this repository or in the published package. The dataset, the embeddings and the model live in your user data folder (or under `data/` in a clone, which `.gitignore` keeps local), and the PDF stays wherever you saved it.

## The local dataset

`pci-dss-mcp-build` turns your PDF into `pci_dss_v4_0_1.json` in your user data folder, one record per control (280: 250 in Requirements 1-12 and 30 in Appendix A1-A3). From a clone, the `scripts/` commands write the same file to `data/processed/`. The format is defined in [`src/pci_dss_build/schema.json`](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/blob/main/src/pci_dss_build/schema.json). Each record has:

| Field | What it holds |
|---|---|
| `id`, `parent_id`, `requirement_number` | The control ID (e.g. `6.4.3`, `9.5.1.2.1` or `A1.1.1`), its parent (`6.4`) and principal requirement (`6`; null for Appendix A controls). The file holds short IDs; the server adds the `PCI-DSS-4.0.1:` prefix when it loads the file, so tool results carry canonical IDs such as `PCI-DSS-4.0.1:6.4.3` |
| `requirement_title`, `section_title` | The headings the control sits under |
| `defined_approach_requirement` | The requirement text |
| `customized_approach_objective`, `is_customized_approach_allowed` | The customized-approach objective, if the control allows that approach |
| `effective_date_status` | `immediate`, or `post_march_2025` for the 51 controls that were future-dated until 31 March 2025 (47 in Requirements 1-12, 4 in Appendix A) |
| `applicability_notes`, `guidance` | Notes and guidance from the standard |
| `testing_procedures` | Each procedure's ID, its action verb (Examine, Interview, Observe, Test) and text |
| `related_requirements` | Other control IDs the text refers to |
| `evidence_types`, `frequency`, `applicable_components`, `data_elements_in_scope`, `automation_potential`, `keywords`, `saq_applicability` | Estimates added by keyword rules: useful for search and triage, but approximate and not part of the standard. Tool results return them under a `derived` key with a note that says so. Appendix A3 controls map to no SAQ, so their `saq_applicability` is empty. |

No AI model takes part in the build. A fixed parser reads the PDF, with the two PDF libraries pinned to exact versions in the `[build]` extra, so every user's build runs the same parser. It accepts only PCI DSS v4.0.1.

After parsing, the builder reads the PDF again with the second library and checks three things: every text field appears word for word in its PDF column and in document order, no table text was left out, and every requirement and testing-procedure ID printed in the PDF was extracted. The result is in the "Source fidelity" section of `extraction_report.md`. If any check fails, the build stops with an error and writes no dataset.

The extraction can also be cross-checked against the PCI SSC Prioritized Approach workbook (`--workbook`; all 260 IDs in Requirements 1-12, A1 and A2 match, and the workbook has no A3), and the validation step checks the schema, duplicate IDs, completeness and leftover page headers or footers. The builder is a separate package (`pci_dss_build`, installed with the `[build]` extra) that the server never imports.

## Search

`search_pci_controls` scores controls two ways and combines the two into one score from 0 to 1, before applying filters:

1. **BM25** over IDs, titles, requirement text, guidance, keywords and SAQ tags. Acronyms such as PAN, SAD, SRI, CSP, HSM, TLS, AES, MFA and WAF are expanded with the words the standard uses, at half weight so they never drown out your own terms.
2. **Semantic similarity** with `sentence-transformers/all-MiniLM-L6-v2` (ONNX via `fastembed`, CPU only). Control embeddings are precomputed by `pci-dss-mcp-build` (from a clone, `scripts/build_embeddings.py`) and stored with the model next to the dataset; the server loads the model with downloads disabled. The builder gives everyone read access to the model folder, so the Docker image's non-root user can load it from a read-only mount.

The keyword score of a control is its BM25 score divided by the best BM25 score for the query. With embeddings, the score is 0.45 of that plus 0.55 of the cosine similarity. Matches that score under 0.45 are left out, so a query about something the standard does not cover returns no matches. An empty query returns none.

Requirement IDs in a query are looked up, not ranked. An ID alone, a canonical ID, or an ID after "Req", "Requirement" or "Control" returns exactly that control with score 1.0. A bare number inside a sentence may be a version number, so its control comes first with score 1.0 and the ranked matches follow. A section ID such as `6.4` is ranked, with the controls under it first.

If the embeddings are missing, or stale because the dataset changed, search falls back to BM25. Results do not say which mode ran: the server's first line on stderr says `search: hybrid` or `search: lexical`. The server loads the embedding model when it starts, so it is ready about 0.8 s after launch (about 0.5 s without embeddings) and every search, the first one too, takes a few milliseconds. The results of the last 512 different searches are kept in memory, so a repeated search is answered at once.

`benchmark_mcp.py` in the repository root measures the latency, result size and ID form of the search and the code scanner: `uv run python benchmark_mcp.py`.

## Security model

- **Read-only and offline.** No file writes, network calls or subprocesses. Tests enforce this, including one that blocks sockets during semantic search.
- **Input caps.** Code, config and HTML up to 500,000 characters, directory paths 4,096, queries 500, other text parameters 100.
- **No card data or secrets in output.** Every result passes through a sanitizer that masks Luhn-valid card numbers (first 6 / last 4) and redacts track data and well-known secret formats. Scanners also hide secret values they find.
- **Untrusted content is marked.** Anything quoted from scanned input is wrapped in `<scanned_artifact>` tags, and look-alike tags inside it are neutralized, so a malicious comment cannot pose as instructions to the assistant.
- **Contained directory audits.** `audit_directory` resolves paths first, refuses system and home roots, never follows symlinks and opens files with `O_NOFOLLOW`.
- **Opt-in audit log.** `PCI_MCP_AUDIT_LOG=1` writes one metadata-only JSON line per tool call to stderr (tool, status, latency, finding count; never inputs).

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PCI_DSS_DATA_PATH` | `data/processed/pci_dss_v4_0_1.json` in the current folder or a clone, else `pci_dss_v4_0_1.json` in your user data folder (Docker: `/app/data/processed/pci_dss_v4_0_1.json`) | Dataset file to load |
| `PCI_MCP_AUDIT_LOG` | off | `1` turns on the audit log |
