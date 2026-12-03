# Tools Reference

The server has 5 read-only tools and 1 resource. You don't need to name the tools: ask in plain language and the assistant picks them from their descriptions.

Every tool result starts with `"advisory_only": true`. Full results end with a `disclaimer` and a `registry` block (`schema_version`, `last_updated`). `search_privacy_rules` and `evaluate_cross_border_transfer` return a short result instead: one line of compact JSON with IDs and values only, and no disclaimer or registry block unless you pass `detail=true`.

**Codes** are ISO 3166-1 alpha-2 (`GB`, `DE`, `BR`) or ISO 3166-2 (`US-CA`, `CA-QC`), plus `EU`, `US-FEDERAL`, `AE-DIFC` and `AE-ADGM`; `UK` and `EL` are accepted for `GB` and `GR`, and case, spaces and underscores don't matter (`us_ca` works). The law names `GDPR`, `UK GDPR`, `CCPA`, `CPRA`, `LGPD`, `PIPL`, `DPDP`, `DIFC` and `ADGM` work as codes too. How a code without a record of its own is answered is on [Jurisdictions and Coverage](Jurisdictions-and-Coverage#how-codes-are-resolved).

**IDs:** every record has a canonical ID, `PRIVACY:<code>` (`PRIVACY:US-CA`), and every rule in it `PRIVACY:<code>:<RULE>` (`PRIVACY:US-CA:BREACH_NOTIFY`). Results carry them in `id`, and every tool accepts an ID wherever it takes a code. Every tool description ends with a rule for the assistant: cite an `id` exactly as returned, and never change, shorten or infer one.

**Deadlines** are given in the unit the law itself states and are never converted. A deadline is `{"value": 30, "unit": "days"}`, or `null` when the law sets no fixed period. The unit is `hours`, `days` (calendar days), `business days` or `months`: the EU's breach deadline is 72 hours, California's is 30 days, Brazil's is 3 business days, and the EU's deadline for an access request is 1 month. The server instructions tell the assistant to repeat a deadline in the unit returned.

## Rule search

### `search_privacy_rules`

*"GDPR breach notification deadline"*, *"How long for a DSAR in California?"*, *"PRIVACY:BR:CHILDREN"*

| Parameter | Values |
|---|---|
| `query` | A jurisdiction by code (`GB`, `US-CA`), law (`GDPR`, `CCPA`) or name (`Germany`), and optionally a rule; or a rule ID |
| `limit` | How many matches to return: 3 by default, 50 at most |
| `detail` | `false` (default) or `true` |

Use it for a quick, exact answer to a deadline or threshold question, or to find the rule ID to cite. It returns `matches`, each with `id`, `title`, `score`, `value` and `unit`, and `total`, the number of rules that matched. For example, *"California breach notification deadline"*:

```json
{"advisory_only":true,"matches":[{"id":"PRIVACY:US-CA:BREACH_NOTIFY","title":"Breach notification deadline","score":1.0,"value":30,"unit":"days"}],"total":1}
```

| Rule | `value` |
|---|---|
| `DSAR` | The deadline to answer an access request, with its `unit` |
| `BREACH_NOTIFY` | The deadline to report a breach, with its `unit` |
| `CONSENT` | The consent model: `opt-in`, `opt-out` or `notice` |
| `CHILDREN` | The consent age, with `unit` `years` |
| `SENSITIVE` | Consent for sensitive data: `explicit-opt-in`, `opt-in`, `opt-out` or `notice` |
| `GPC` | `true` or `false`: whether Global Privacy Control must be honored |
| `TRANSFER` | None: call `evaluate_cross_border_transfer` with a destination |

- A `null` value means the law sets no fixed number.
- A query that names a jurisdiction but no rule lists its 7 rules in the order above. `California` returns 3 of 7: when `total` is larger than the number returned, call again with `limit` set to `total`.
- A rule ID in the query (`PRIVACY:US-CA:BREACH_NOTIFY`) returns that rule alone.
- `score` is the share of the query's words that the rule covers. Matches under 0.45 are left out, so a query about something outside the 7 rules, such as penalties, returns no matches: use `get_jurisdiction_compliance` for those.
- `"fallback": true` means no jurisdiction was recognized, or it has no record, and the values are the EU GDPR baseline, not local law. *"Mexico breach"* returns:

  ```json
  {"advisory_only":true,"matches":[{"id":"PRIVACY:EU:BREACH_NOTIFY","title":"Breach notification deadline","score":0.5,"value":72,"unit":"hours"}],"total":1,"fallback":true}
  ```

- `"needs_subnational_resolution": true` (since 0.2.1) means the query named the US without a state. The values are the federal sectoral rules (`PRIVACY:US-FEDERAL`), not a state's law: the assistant asks which state applies and searches again with its code (`US-CA`). *"US breach notification deadline"* returns:

  ```json
  {"advisory_only":true,"matches":[{"id":"PRIVACY:US-FEDERAL:BREACH_NOTIFY","title":"Breach notification deadline","score":1.0,"value":60,"unit":"days"}],"total":1,"needs_subnational_resolution":true}
  ```

- `"resolved_via": "parent"` (since 0.2.3) means the state or province named has no record of its own, and the values are its country's. For a US state they are the federal sectoral rules only, and the state's own breach notification statute also applies. `"own_law_not_covered": true` is added when the state or province has its own privacy law that the registry does not cover yet (`CA-AB`, `CA-BC`): the country's values are then a baseline only. *"US-WY breach notification deadline"* returns:

  ```json
  {"advisory_only":true,"matches":[{"id":"PRIVACY:US-FEDERAL:BREACH_NOTIFY","title":"Breach notification deadline","score":1.0,"value":60,"unit":"days"}],"total":1,"resolved_via":"parent"}
  ```

- `value` is the headline number only. `detail=true` adds `note` (the conditions, the exceptions and who must be told by when), `source_url` and `last_verified` to each match, and the `disclaimer` and `registry` block to the result. Use it before you give someone a deadline to act on. `CONSENT` has no note.

## Obligations

### `get_jurisdiction_compliance`

*"What does LGPD require?"*, *"What applies to children's data in Quebec?"*

| Parameter | Values |
|---|---|
| `jurisdiction_code` | A code or ID, as above |
| `data_category` | `standard` (default), `sensitive` or `children` |

Returns `jurisdiction`: the full record, with its `id`, the framework and regulator, `consent_model` (`opt-in`, `opt-out` or `notice`), `lawful_bases_required`, `dsar_deadline` and `dsar_notes`, `breach_deadline` and `breach_notes`, `dpo_mandatory_conditions`, `mandatory_disclosures`, `mandatory_ui_controls`, `sensitive_data_consent`, `children_age_threshold`, `max_penalty`, the consent headline (`profile`, `honor_gpc_signal`), the transfer rules, and `effective_date`, `source_url`, `sources` and `last_verified`. `category_rules` holds the rules for the data category you asked about. A `routing` note appears when the answer is not an exact match.

`US` on its own returns no record. You get `needs_subnational_resolution: true`, a `message`, the 25 state `options` as IDs (`PRIVACY:US-CA`) and the `federal_baseline` (HIPAA, COPPA, GLBA), so the assistant can ask which state applies.

## Consent banners

### `get_consent_requirements`

*"What does our cookie banner need in France?"*, *"Do we have to honor GPC in Colorado?"*

| Parameter | Values |
|---|---|
| `jurisdiction_code` | A code or ID, as above |
| `tracking_type` | `essential`, `analytics`, `advertising` or `ai_training` |

Returns `opt_in_required` (consent before it starts), `opt_out_link_required` (a visible opt-out, such as "Do Not Sell or Share"), `honor_gpc_signal` (whether Global Privacy Control and other universal opt-out signals must be honored) with `gpc_notes`, `notes` on the rule, the `banner_elements` the banner or notice must show, plus the `consent_model` and `mandatory_ui_controls`. `jurisdiction` is a summary of the record that answered, with its `id`.

For example, an ad pixel for California users:

```json
{"opt_in_required": false, "opt_out_link_required": true, "honor_gpc_signal": true}
```

## Cross-border transfers

### `evaluate_cross_border_transfer`

*"Can we host UK customer data in the US?"*, *"Can our Chinese subsidiary send HR data to Germany?"*

| Parameter | Values |
|---|---|
| `origin_code` | Where the data is (the law that decides): a code or ID |
| `destination_code` | Where it goes: a code or ID |
| `data_category` | `standard` (default), `sensitive` or `children` |
| `detail` | `false` (default) or `true` |

Returns a short verdict: `id` (`PRIVACY:<origin>:TRANSFER`), `to` (the destination code), `status` and `risk` (`low`, `medium` or `high`). `"fallback": true` is added when the origin has no record and the EU GDPR baseline was used. `"own_law_not_covered": true` (since 0.2.4) is added when the origin is a state or province with its own privacy law that the registry does not cover yet (`CA-AB`, `CA-BC`): the verdict is its country's, a baseline only. A `US` origin needs no state, because the transfer rules are the same in every state. For example, from the UK to the US:

```json
{"advisory_only":true,"id":"PRIVACY:GB:TRANSFER","to":"US","status":"conditional","risk":"low"}
```

`status` is one of:

| Status | Meaning |
|---|---|
| `adequate` | The data may go without an extra mechanism (adequacy decision, same country, or a law that only restricts named destinations) |
| `conditional` | Adequate only if a condition holds, for example a US recipient certified under the Data Privacy Framework |
| `restricted` | A mechanism is needed: `detail=true` lists them in order |
| `prohibited` | The law bans it for this data category, such as bulk sensitive data from the US to a country of concern |

Pass `detail=true` whenever the status is not `adequate`, or you need to act on the answer. It returns the full result, also as one line of JSON: `adequacy_status` and `risk_level` (the same values as `status` and `risk`), the `reason`, `required_mechanisms`, `warnings` (a destination that is partly prohibited), the origin's `origin_transfer_notes` and `origin_localization`, its `sources`, the `origin` and `destination` summaries, a `routing` note when the origin has no record of its own (not for `US`, which needs no state for a transfer; since 0.2.2), and the `disclaimer` and `registry` block. The transfer is judged by the origin's law; the destination record is shown for context only.

## Comparing jurisdictions

### `compare_jurisdictions`

*"We launch in the UK, EU, California and Brazil: what's the strictest bar?"*

| Parameter | Values |
|---|---|
| `jurisdiction_codes` | A list of 2 to 30 codes or IDs |
| `data_category` | `standard` (default), `sensitive` or `children` |

Returns `jurisdictions` (one row for each code, naming its record by canonical ID in `jurisdiction`), `strictest` and `differences` (the fields that differ). `strictest` is the highest common denominator: the strictest consent model and sensitive-data consent, whether any jurisdiction needs a lawful basis, the shortest `dsar_deadline` and `breach_deadline`, the highest children's age, whether any needs GPC support, opt-in per tracking type, and every DPO condition and mandatory UI control. Each value comes with `from`, the jurisdictions that set it. Build to it and you meet all of them for those fields.

The shortest deadline is shown as its own law states it. To order deadlines in different units, five business days count as a week and twelve months as a year. For `["GB", "EU", "US-CA", "BR"]`, the two deadlines in `strictest` are:

```json
{"dsar_deadline": {"value": 15, "unit": "days", "from": ["BR"]}, "breach_deadline": {"value": 72, "unit": "hours", "from": ["GB", "EU"]}}
```

## Resource

`privacy://registry/frameworks`: the index of every jurisdiction, with its `id`, code, name, region, phase, status, framework, regulator and its URL, effective date, `source_url`, `last_verified` and, for EU member states, `inherits`. It also carries `advisory_only` and the registry's schema version and update date.

## Limits and errors

- Each text parameter is capped at 40 characters, `query` at 200, and a list at 30 items. A `limit` outside 1 to 50 is brought into that range.
- A wrong value is a clear error and the session carries on: for example "… is not a jurisdiction code. Use ISO 3166-1 alpha-2 (GB, BR, IN), ISO 3166-2 (US-CA, CA-QC) or one of EU, US-FEDERAL, AE-DIFC, AE-ADGM.", or "tracking_type must be one of: essential, analytics, advertising, ai_training."
