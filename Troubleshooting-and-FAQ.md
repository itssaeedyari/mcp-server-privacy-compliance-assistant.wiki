# Troubleshooting and FAQ

## Troubleshooting

| Symptom | Fix |
|---|---|
| The client says the server failed to start | Use the full path to `uvx` as `command` (`which uvx` / `where uvx`): desktop apps often do not see your shell's `PATH`. |
| `uvx: command not found` | Install [uv](https://docs.astral.sh/uv/getting-started/installation/). |
| The server is not shown in the client | Check the JSON (a missing comma breaks the whole file), make sure the `"privacy"` entry sits next to your other servers, and fully restart the client. |
| You still get an old version, or old legal data | uvx caches packages: run `uvx mcp-server-privacy-compliance-assistant@latest` once, or pin the version in `args`. |
| `… is not a jurisdiction code` | Use ISO codes: `GB`, `DE`, `BR`, `US-CA`, `CA-QC`, or `EU`, `US-FEDERAL`, `AE-DIFC`, `AE-ADGM`. Country names such as "Germany" are not accepted. |
| California returns Canada's rules | `CA` is Canada. California is `US-CA`. |
| `US` returns a list of states instead of rules | By design: the US has no comprehensive federal privacy law. Pass a state code, or `US-FEDERAL` for HIPAA, COPPA and GLBA. |
| The answer says `fallback_applied` | That country has no record yet, so you got the EU GDPR baseline. Treat it as a starting point, not local law. |
| `jurisdiction_codes must be a list of 2 to 30 codes` | `compare_jurisdictions` needs at least two codes and at most 30. |
| A value looks wrong or out of date | Check the record's `source_url` and `last_verified`, and the data file's `open_questions`. Then send a correction: see [Contributing](Contributing). |

## FAQ

**Is this legal advice?**
No. Every result carries `advisory_only: true`. It tells engineering and product teams which rules are likely to apply and where they are written; whether they apply to your processing, and how, is for qualified counsel.

**How current is the data?**
The registry was last updated on 2026-12-02, and every record carries its own `last_verified` date and sources. Laws change: check the date and the sources before relying on a value, and update the package to get corrections.

**Why does a country I asked about return GDPR?**
It has no record yet. GDPR is the high-water mark: meeting it usually meets local law, but local rules such as data localization, registration with the regulator or local-language notices may still apply. The result says so with `fallback_applied`.

**Does the server see my data?**
No. Its inputs are jurisdiction codes, a data category and a tracking type, and it makes no network calls. Your MCP client still sends your prompts and the tool results to its AI model, like any other tool.

**Are laws that are not in force yet included?**
Yes, with `status: enacted_not_yet_effective` and their `effective_date`: India's DPDP duties and the Oklahoma, Louisiana, Alabama and Vermont laws. Plan for them, but don't treat them as current law.

**What does `conditional` mean for a transfer?**
The destination is adequate only if a condition holds, for example a US recipient certified under the EU-US Data Privacy Framework. If the condition doesn't hold, use the next mechanism in `required_mechanisms`.

**Which jurisdictions are covered?**
70: see [Jurisdictions and Coverage](Jurisdictions-and-Coverage). Sector rules for health, finance and telecoms are outside it, apart from a summary of the US federal rules (HIPAA, COPPA, GLBA).

**Why is the version 0.x?**
Field names may still change once it has been used in real clients. 1.0 follows once they settle.

**Can I use the registry data elsewhere?**
Yes. The code and the registry are Apache-2.0. The notes paraphrase the law; the official text is at each record's `source_url`.
