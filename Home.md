# Privacy Compliance Assistant: MCP server

An independent, community-maintained [MCP](https://modelcontextprotocol.io) server that gives your AI assistant the **data privacy rules of 70 jurisdictions**. Ask what a law requires, what a consent banner must do, whether personal data may move to another country and how, or what the strictest common bar is when you launch in several places at once. Each answer comes from the regional law that applies: EU GDPR and each member state, UK GDPR, Swiss FADP, CCPA/CPRA and 24 other US state laws, PIPEDA and Quebec Law 25, LGPD, PIPL, DPDP, APPI, PIPA, PDPA, the Australian Privacy Act, POPIA, UAE PDPL, DIFC, ADGM and Saudi PDPL. It works with any MCP client, such as Claude Desktop, Cursor, VS Code and Claude Code, and it runs offline as soon as it is installed.

Statutory deadlines, thresholds and penalties come from a bundled, versioned registry in which every record cites its official sources and the date it was last checked, never from a model's memory.

![Quick tour: connect with uvx, look up Brazil's LGPD, consent rules for California and Germany, cross-border transfers and a four-region launch comparison](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/raw/main/docs/demo.gif)

> **⚠️ Disclaimer & Legal Notice**
>
> * **Not legal advice:** every tool result carries `"advisory_only": true`. Results are operational guidance for engineering and product teams, not legal counsel. Confirm with qualified counsel before you rely on them.
> * **Experimental release:** an experimental, community-maintained open-source project, provided *"as-is"* without warranties of any kind. Laws change: check each record's `source_url` and `last_verified` date.
> * **No official affiliation:** not affiliated with, endorsed, sponsored or certified by any data protection authority, legislature or government named in it. See [NOTICE](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/NOTICE).

## Start here

| If you want to... | Read |
|---|---|
| Install it (one line in your client config) | [Installation](Installation) |
| Use it from Claude Desktop, Cursor, VS Code, Claude Code or Docker | [Connecting Clients](Connecting-Clients) |
| Know what each tool does, its inputs and its results | [Tools Reference](Tools-Reference) |
| See every jurisdiction, how codes are resolved and where the values come from | [Jurisdictions and Coverage](Jurisdictions-and-Coverage) |
| Use it together with the OWASP ASVS and PCI DSS assistants | [Working with the Security Assistants](Working-with-the-Security-Assistants) |
| Understand the registry, the transfer logic and the security model | [How It Works](How-It-Works) |
| Fix a problem or find a quick answer | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Correct a value, add a jurisdiction or send a pull request | [Contributing](Contributing) |

## At a glance

- **5 read-only tools and 1 resource:** a rule search, obligations by jurisdiction, consent-banner rules, cross-border transfer checks and multi-region comparisons, plus an index of the registry.
- **70 jurisdictions:** the EU and all 27 member states, 25 US states plus the federal sectoral rules, and 16 other regimes across Europe, the Americas, APAC, the Middle East and Africa.
- **Exact IDs and deadlines:** every record and rule has a canonical ID to cite (`PRIVACY:US-CA`, `PRIVACY:US-CA:BREACH_NOTIFY`), and a deadline is given in the unit the law itself states, never converted.
- **Sourced and dated:** every record has `effective_date`, `source_url`, `sources` and `last_verified`; the registry has a schema version and an update date.
- **Offline and read-only:** no network calls, no file writes, no subprocesses. The inputs are jurisdiction codes and a short search query, never your data.
- **License:** Apache-2.0 for the code and the registry. See the [repository](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant), the [releases](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/releases), the [PyPI package](https://pypi.org/project/mcp-server-privacy-compliance-assistant/), the [announcement post](https://saeedyari.com/blog/open-source-privacy-compliance-mcp-server) and the [issue tracker](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/issues).
