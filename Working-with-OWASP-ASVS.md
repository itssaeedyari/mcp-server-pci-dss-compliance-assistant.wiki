# Working with OWASP ASVS

PCI DSS Requirement 6.2.4 asks you to prevent common software attacks. The [OWASP ASVS security assistant](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant) is a separate, companion MCP server that spells out what that means for application code. It ships with OWASP ASVS 5.0.0, so there is no dataset to build, and it scans code, HTTP headers and nginx for issues such as unsafe deserialization, JWT signature bypasses, disabled TLS verification and missing security headers.

This server works without it. Connect both for payment applications. MCP servers do not call each other: the assistant in your client uses both, and each server's instructions tell it how to use the other.

## Setup

Build the PCI DSS dataset first ([Installation](Installation)), then add both servers to your client:

```json
{
  "mcpServers": {
    "pci-dss": {
      "command": "uvx",
      "args": ["mcp-server-pci-dss-compliance-assistant"]
    },
    "asvs": {
      "command": "uvx",
      "args": ["mcp-server-asvs-security-assistant"]
    }
  }
}
```

VS Code uses `"servers"` and adds `"type": "stdio"` to each entry; see [Connecting Clients](Connecting-Clients). Use v2.0.0 or later of this server with v0.2.0 or later of the ASVS server: from these versions on, both write IDs in the same form.

## How they link

- **Shared IDs.** Both servers write every ID with its standard and version: `PCI-DSS-4.0.1:6.2.4`, `ASVS-5.0.0:V1.2.4`. An ID from one server can be passed to the other as it is. Findings here carry ASVS IDs in `asvs` (`asvs_requirement_ids` with `detail=true`), and the full `audit_directory` report adds `by_asvs_requirement` to its summary. The ASVS server's findings carry PCI DSS IDs in `pci` (`pci_dss_ids` with `detail=true`). Its requirement records carry them in `pci_dss_ids`, and its checklists show them. Each server's instructions tell the model to look the other standard's IDs up on the other server: ASVS IDs with `get_asvs_requirement`, PCI DSS IDs with [`get_requirement_details`](Tools-Reference#get_requirement_details).
- **Short results on both.** Both servers return short search and scan results by default. The ASVS server's `search_asvs_requirements` returns `matches` (`id`, `title`, `score`) and `total`, like `search_pci_controls` here. Its scanners return `line`, `id`, `pci` and `cwe` for each finding, and the full report with `detail=true`.
- **Mapping and conflicts.** The ASVS server's `get_pci_dss_mapping` lists the ASVS requirements behind a PCI DSS requirement, and back. It also notes where the standards disagree, such as password composition (8.3.6), periodic password changes (8.3.9) and lockout (8.3.4). For systems in PCI DSS scope the PCI DSS rule applies. The full table is on the ASVS wiki's [Working with PCI DSS](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/wiki/Working-with-PCI-DSS) page.
- **One review.** The ASVS server's `unified_compliance_review_prompt` runs both servers' `audit_directory` on the same folder, with `detail` true. It merges findings that share a file and line into one table with PCI DSS, ASVS and CWE columns. `pci_code_review_prompt` here also runs the ASVS code scanner when that server is connected, and adds an ASVS column to its table.

## Which server finds what

| Area | This server | ASVS server |
|---|---|---|
| Card numbers, track data, CVV/PIN handling | Yes | No |
| SQL built from strings | Yes (6.2.4, V1.2.4) | Yes, plus OS command and template injection, `eval`, HTML sinks and path traversal |
| Hardcoded secrets and keys | Yes | Yes |
| Weak cryptography | Yes | Yes, plus fast password hashing and weak randomness |
| Deserialization, XXE, JWT and TLS verification, CORS, cookies, debug mode | No | Yes |
| Containers, Kubernetes and Terraform (AWS) | Yes | No |
| nginx and HTTP headers | nginx | nginx and raw HTTP response headers |
| Payment page scripts | Subresource Integrity, CSP and a script inventory | CSP and other security headers, no SRI check |
| Requirement lookup | PCI DSS v4.0.1, from your local dataset | OWASP ASVS 5.0.0, bundled |

When both report the same line, the merged finding keeps both IDs. [Scanner Rules](Scanner-Rules) lists the ASVS requirement each check here reports.

## Example

A weak hash in payment code, from `scan_code_snippet_for_pci`:

```json
{"findings":[{"line":1,"id":"PCI-DSS-4.0.1:3.5.1","asvs":["ASVS-5.0.0:V11.4.1"]}]}
```

The same finding in the full report, with `detail=true`:

```json
{
  "severity": "high",
  "pci_requirement_id": "PCI-DSS-4.0.1:3.5.1",
  "issue_description": "Weak or deprecated cryptography: MD5.",
  "remediation_step": "Use AES-GCM (or another authenticated mode) for encryption. To hash card numbers, use a keyed cryptographic hash ...",
  "related_requirement_ids": ["PCI-DSS-4.0.1:3.5.1.1"],
  "asvs_requirement_ids": ["ASVS-5.0.0:V11.4.1"],
  "line": 1,
  "evidence": "<scanned_artifact>h = hashlib.md5(pan)</scanned_artifact>"
}
```

Ask the assistant something like *"Review this checkout service for PCI DSS and OWASP ASVS issues"*, and with both servers connected it reports each issue once, with both requirement IDs.
