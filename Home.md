# PCI DSS Compliance Assistant: MCP server

An independent, community-maintained [MCP](https://modelcontextprotocol.io) server that helps developers check code and configuration for **PCI DSS v4.0.1** readiness, and answers questions from a knowledge base **you build locally** from your own copy of the standard. It works with any MCP client, such as Claude Desktop, Cursor and VS Code.

![Quick tour: install, build the local dataset, connect an MCP client, then ask questions and audit code](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/raw/main/docs/demo.gif)

> **⚠️ Disclaimer & Legal Notice**
>
> * **Experimental Release:** This tool is currently released as an **experimental, community-maintained open-source project**. It is provided *"as-is"* without warranties of any kind and is under active development.
> * **Basis of Implementation:** The parsing logic, rule mappings, and helper tools in this repository are structured around the **PCI DSS v4.0.1** standard documents. However, this repository does **not** redistribute any copyrighted PCI SSC documents; users must obtain official files directly from the PCI Security Standards Council.
> * **No Official Affiliation:** *PCI DSS* and *PCI Security Standards Council* are registered trademarks of PCI Security Standards Council, LLC. This project is an independent developer utility and is **not** affiliated with, endorsed, sponsored, or certified by PCI SSC.
> * **Not a Formal Assessment:** This tool is intended solely to assist developers and security teams with technical readiness and code/configuration hygiene. It does **not** constitute legal/compliance advice and does **not** replace a formal assessment by a Qualified Security Assessor (QSA) or official SAQ/ROC validation.

## Start here

| If you want to... | Read |
|---|---|
| Install it and build your local dataset | [Installation](Installation) |
| Use it from Claude Desktop, Cursor, VS Code or Docker | [Connecting Clients](Connecting-Clients) |
| Know what each tool does and how to ask for it | [Tools Reference](Tools-Reference) |
| See every check the scanners run, with its PCI DSS requirement | [Scanner Rules](Scanner-Rules) |
| Understand the architecture, search and security model | [How It Works](How-It-Works) |
| Fix a problem or find a quick answer | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| See what is planned next | [Roadmap](Roadmap) |
| Report a bug, suggest a rule or send a pull request | [Contributing](Contributing) |

## At a glance

- **11 read-only tools**: requirement lookup and hybrid search, audit-evidence guides, periodic tasks, SAQ checklists, and static checks for code, infrastructure config, payment pages and whole project folders.
- **249 controls** from PCI DSS v4.0.1 Requirements 1-12, extracted on your machine. Nothing from the standard is stored in this repository or in the Docker image.
- **Offline and read-only**: no network calls, no file writes. Card numbers and secrets are masked in every result.
- **Apache-2.0** licensed. See the [repository](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant), the [releases](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/releases) and the [issue tracker](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant/issues).
