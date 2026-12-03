# How It Works

## Architecture

```mermaid
flowchart LR
    subgraph package["privacy-mcp: read-only, offline"]
        meta[("meta.json<br/>groups, consent profiles,<br/>US routing")] --> registry["registry.py<br/>routing, inheritance, search,<br/>transfers, comparison"]
        records[("jurisdictions/*.json<br/>one record per law,<br/>sources + last_verified")] --> registry
        tools["server.py<br/>5 tools, 1 resource<br/>advisory_only on every result"] --> registry
        tools --> security["security.py<br/>input caps, audit log"]
    end
    client["MCP client"] <-- "stdio" --> tools
```

- **`server.py`** registers the tools and the resource. Every tool goes through one decorator that checks the input limits, turns invalid input into a clear error, writes the audit log and ends the tool's description with the rule to cite IDs exactly as returned. Every result carries `advisory_only`. Full results also carry the disclaimer and the registry version; `search_privacy_rules` and `evaluate_cross_border_transfer` return one line of compact JSON without them, unless `detail=true`.
- **`registry.py`** loads the data once, resolves codes, applies inheritance and consent profiles, and does the rule search, the transfer evaluation and the comparison.
- **`data/`** holds the registry: `meta.json` and one JSON file per group of jurisdictions.

## The registry

`meta.json` holds the schema version (2.0.0), the `last_updated` date, the country groups used in transfer rules (`@EU`, `@EEA`, `@US_COUNTRIES_OF_CONCERN`), the four consent profiles and the routing rule that makes `US` ask for a state.

Each jurisdiction record has the identity fields (`code`, `name`, `region`, `phase`, `status`, `framework`, `regulator`), the obligations (`consent_model`, `lawful_bases_required`, `dsar_deadline`, `breach_deadline`, `dpo_mandatory_conditions`, `mandatory_disclosures`, `mandatory_ui_controls`, `sensitive_data_consent`, `children_age_threshold`, `max_penalty`, each with notes), a `consent` block, a `transfer` block and the audit fields (`effective_date`, `source_url`, `sources`, `last_verified`). The full schema is in [CONTRIBUTING.md](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/CONTRIBUTING.md#the-registry).

- **Deadlines:** `dsar_deadline` and `breach_deadline` are stored as the law states them, `{"value": 3, "unit": "business days"}`, or `null` when the law sets no fixed period. The unit is `hours`, `days` (calendar days), `business days` or `months`, and a value is never converted from one unit to another.
- **IDs:** a record's canonical ID is built from its code, `PRIVACY:<code>`, and a rule's from the code and the rule, `PRIVACY:<code>:<RULE>`. They are not stored in the data files.
- **Inheritance:** EU member states have `"inherits": "EU"` and list only what national law changes.
- **Consent:** a record names a profile and overrides only the tracking types where it differs.
- **US states** use `"transfer": {"same_as": "US-FEDERAL"}`, since state privacy laws don't restrict transfers.

A test checks every record on every change: required fields and types, allowed values, https sources, dates against the status, consent profiles and overrides, every code and group a transfer rule refers to, inheritance, that each deadline is stated in its own note in the same unit, and that each roadmap phase is complete.

## Rule search

`search_privacy_rules` answers from seven rules per record: `DSAR`, `BREACH_NOTIFY`, `CONSENT`, `CHILDREN`, `SENSITIVE`, `GPC` and `TRANSFER`.

1. A rule ID in the query (`PRIVACY:US-CA:BREACH_NOTIFY`) returns that rule alone, with score 1.0.
2. Otherwise the jurisdictions the query names are resolved like any code. A jurisdiction can be named by canonical ID, law name, jurisdiction name or code; inside a sentence, a two-letter code counts only in capitals (`DE breach`, not `de breach`).
3. If no jurisdiction is recognized, or the one named has no record, the `EU` record answers and the result has `fallback: true`. If the query names `US` without a state, the `US-FEDERAL` record answers and the result has `needs_subnational_resolution: true` (since 0.2.1). If it names a state or province without a record of its own (`US-WY`, `CA-ON`), its country's record answers and the result has `resolved_via: parent` (since 0.2.3), plus `own_law_not_covered: true` when it has a law of its own that the registry does not cover.
4. Each rule scores the share of the remaining words it covers, after common words such as "deadline" and "what" are left out. Rules under 0.45 are dropped. If no words remain, all seven rules are listed in the order above.
5. `limit` (3 by default, 50 at most) cuts the list; `total` counts every match.

Each match carries the rule's value as the record holds it, so a deadline keeps its unit. Results for the last 512 queries are cached.

## Transfer evaluation

`evaluate_cross_border_transfer` applies the origin's rules in this order:

1. Same code: not a cross-border transfer (`adequate`).
2. The destination is prohibited for this data category: `prohibited`.
3. The destination is prohibited only for other data categories: `restricted`, with the prohibition as a warning.
4. Same country, and the origin doesn't restrict domestic transfers: `adequate`. Quebec, DIFC and ADGM do restrict them, so their transfers to the rest of the country are evaluated like any other.
5. The destination is on the origin's adequate list (a code, a group such as `@EEA`, or `*` for laws that only restrict named countries, such as India's DPDP Act and US federal law): `adequate`.
6. The destination is adequate only under a condition (for example the EU-US Data Privacy Framework): `conditional`, with that mechanism first.
7. Otherwise: `restricted`, with the origin's mechanisms in order.

The tool returns the verdict only by default (`id`, `to`, `status`, `risk`). With `detail=true` it returns the reason, the mechanisms, the warnings, the origin's transfer notes and the sources.

**Risk:** `low` for adequate and conditional; for restricted, the origin's base risk (`medium` by default, `high` where government approval is needed, as in China), one level higher for sensitive or children's data; `high` for prohibited and partly prohibited destinations.

## Comparison

`compare_jurisdictions` resolves each code like the other tools and takes the strictest value per field: the strictest consent model and sensitive-data consent (notice < opt-out < opt-in < explicit opt-in), the shortest DSAR and breach deadlines that are set, each shown as its own law states it, the highest children's age, opt-in per tracking type if any jurisdiction needs it, GPC if any needs it, and the union of DPO conditions and mandatory UI controls. Each strictest value lists the jurisdictions that set it. To order deadlines in different units, five business days count as a week and twelve months as a year; nothing is converted in the result. Each row names its record by canonical ID in `jurisdiction`.

## Security model

- **Read-only and offline:** the server writes no files, makes no network calls and starts no subprocesses. A test fails if its code imports networking or subprocess modules or opens a file for writing.
- **No user data:** the inputs are jurisdiction codes, a data category, a tracking type and a short search query.
- **Validated input:** each text parameter is capped at 40 characters (the search query at 200) and lists at 30 items, and a code must match the ISO format before any lookup.
- **Advisory on every result:** every tool result and the registry index carry `advisory_only: true`. Full results and the index also carry a disclaimer that tells the assistant the result is operational guidance, not legal advice; the two short results leave it to the server instructions, which say the same.
- **Exact IDs and units:** every tool description ends with a rule to cite an `id` exactly as returned, and the server instructions tell the assistant to repeat a deadline in the unit returned and never to convert it.
- **Docker:** the image runs as a non-root user and needs no network, no writable filesystem and no mounted folders.

## Configuration

| Variable | Default | Effect |
|---|---|---|
| `PRIVACY_MCP_AUDIT_LOG` | unset | Set to `1` to log one JSON line per tool call to stderr: tool name, status, error type and latency. Never inputs or results. |
