# Working with the Security Assistants

This server covers the **law** that applies to personal data. Two companion servers cover the **security** of the code that handles it:

| Server | Covers | Install |
|---|---|---|
| Privacy compliance assistant (this one) | Obligations, consent, transfers and launch comparisons for 70 jurisdictions | `uvx mcp-server-privacy-compliance-assistant` |
| [OWASP ASVS security assistant](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant) | OWASP ASVS 5.0.0 requirements, level checklists and security checks for code, headers, nginx and projects | `uvx mcp-server-asvs-security-assistant` |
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

The ASVS and PCI DSS servers share requirement IDs: findings from one carry the other's IDs, and they have a joint review prompt. This server works at a different level, on laws and jurisdictions rather than requirement IDs, so it shares no IDs with them. They meet in the review itself:

- **Breach notification:** the security servers help you prevent and detect incidents; this one gives the deadline to notify each regulator and the people affected (`breach_notification_hours`, `breach_notes`).
- **Sensitive data:** ASVS covers how to protect it in code (encryption, access control, logging); this one says whether you need consent to collect it at all, per jurisdiction (`data_category: sensitive`).
- **Hosting and vendors:** the security servers check the configuration; this one checks whether the data may legally go to that region or vendor (`evaluate_cross_border_transfer`).
- **Card data:** PCI DSS applies wherever card data is; privacy law applies on top, because a cardholder's name and transaction history are personal data.

## A combined review

For example:

> We are launching a checkout for customers in the UK, Germany and California, hosted in AWS us-east-1. Use the privacy, ASVS and PCI DSS tools: list the privacy obligations and the strictest common bar, check the transfer from the UK and Germany to the US, and review this payment handler against ASVS level 2 and PCI DSS.

The assistant would call `compare_jurisdictions` and `evaluate_cross_border_transfer` here, and the code review and PCI DSS tools on the other servers, then report one plan.
