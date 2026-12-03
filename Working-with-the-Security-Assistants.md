# Working with the Security Assistants

This server covers the **law** that applies to personal data. Two companion servers cover the **security** of the code that handles it:

| Server | Covers | Install |
|---|---|---|
| Privacy compliance assistant (this one) | Obligations, consent, transfers and launch comparisons for 70 jurisdictions | `uvx mcp-server-privacy-compliance-assistant` |
| [OWASP ASVS security assistant](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant) | OWASP ASVS 5.0.0 requirements, level checklists, PCI DSS and HIPAA mappings, and security checks for code, headers, nginx and projects | `uvx mcp-server-asvs-security-assistant` |
| [PCI DSS compliance assistant](https://github.com/itssaeedyari/mcp-server-pci-dss-compliance-assistant) | PCI DSS v4.0.1 lookups and checks for code, infrastructure config and payment pages | `uvx mcp-server-pci-dss-compliance-assistant` |

## Connect all three

[`examples/all_servers.json`](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/examples/all_servers.json) has the three entries side by side:

```json
{
  "mcpServers": {
    "privacy": { "command": "uvx", "args": ["mcp-server-privacy-compliance-assistant"] },
    "asvs": { "command": "uvx", "args": ["mcp-server-asvs-security-assistant"] },
    "pci-dss": { "command": "uvx", "args": ["mcp-server-pci-dss-compliance-assistant"] }
  }
}
```

MCP servers don't call each other. The assistant in your client uses all three in one conversation and combines the answers.

## How they fit together

The ASVS and PCI DSS servers share requirement IDs: findings from one carry the other's IDs, and they have a joint review prompt. This server works at a different level, on laws and jurisdictions rather than security requirements, so it shares no IDs with them. They meet in the review itself:

- **Breach notification:** the security servers help you prevent and detect incidents; this one gives the deadline to report a breach, in the unit the law states, and who must be told (`breach_deadline`, `breach_notes`, or the `BREACH_NOTIFY` rule in `search_privacy_rules`).
- **Sensitive data:** ASVS covers how to protect it in code (encryption, access control, logging); this one says whether you need consent to collect it at all, per jurisdiction (`data_category: sensitive`).
- **Hosting and vendors:** the security servers check the configuration; this one checks whether the data may legally go to that region or vendor (`evaluate_cross_border_transfer`).
- **Card data:** PCI DSS applies wherever card data is; privacy law applies on top, because a cardholder's name and transaction history are personal data.
- **HIPAA:** this server covers the Privacy and Breach Notification Rules, under `US-FEDERAL`. The ASVS server, from version 0.2.0, maps the Security Rule's safeguards to application security requirements with its `get_hipaa_mapping` tool.

## IDs and short results

Each server writes its IDs in one canonical form that names where the ID comes from. Cite them exactly as returned:

| Server | ID form | Example |
|---|---|---|
| Privacy (0.2.0 or later) | `PRIVACY:<code>`, `PRIVACY:<code>:<RULE>` | `PRIVACY:US-CA:BREACH_NOTIFY` |
| OWASP ASVS (0.2.0 or later) | `ASVS-5.0.0:<requirement>` | `ASVS-5.0.0:V6.2.1` |
| PCI DSS (2.0.0 or later) | `PCI-DSS-4.0.1:<requirement>` | `PCI-DSS-4.0.1:6.4.3` |

Searches and scans answer briefly by default. Each server's search returns up to 3 short `matches` and `total`, the number that matched. The scanners of the two security servers return short findings with IDs and lines. Pass `detail=true` to a scanner for its full report, and to this server's search and transfer check for the notes, mechanisms and sources.

If you use the ASVS and PCI DSS servers together, update both: from these versions on they exchange canonical IDs.

## A combined review

For example:

> We are launching a checkout for customers in the UK, Germany and California, hosted in AWS us-east-1. Use the privacy, ASVS and PCI DSS tools: list the privacy obligations and the strictest common bar, check the transfer from the UK and Germany to the US, and review this payment handler against ASVS level 2 and PCI DSS.

The assistant would call `compare_jurisdictions` and `evaluate_cross_border_transfer` here, and the code review and PCI DSS tools on the other servers, then report one plan. Both transfers come back `conditional` (`PRIVACY:GB:TRANSFER`, `PRIVACY:DE:TRANSFER`), so it would ask again with `detail=true` for the condition and the mechanisms.
