# Jurisdictions and Coverage

The registry has 70 jurisdictions, in three phases. Every value below is read from the bundled registry, as of its `last_updated` date; the tools return the full record with notes and sources.

Deadlines are shown in the unit the law itself states (hours, days, business days or months) and are never converted. **DSAR** is the time to answer an access request (`dsar_deadline`). **Breach** is the deadline to report a breach (`breach_deadline`): the record's `breach_notes` say who must be told by then, the regulator, the people affected or both, and give any second deadline. "none fixed" means the law sets no fixed period.

## Coverage

**Phase 1: Core markets**

| Code | Law | Regulator | DSAR | Breach | Children | Status |
|---|---|---|---|---|---|---|
| `EU` | GDPR + ePrivacy Directive | National authorities, EDPB | 1 month | 72 hours | 16 | in force |
| `GB` | UK GDPR, DPA 2018 (as amended by the DUAA 2025), PECR | Information Commission | 1 month | 72 hours | 13 | in force |
| `CH` | FADP (nDSG) | Federal Data Protection and Information Commissioner (FDPIC) | 30 days | none fixed | — | in force |
| `US-FEDERAL` | HIPAA, COPPA, GLBA, FERPA, FTC Act §5, DOJ bulk data rule, PADFA | Federal Trade Commission | 30 days | 60 days | 13 | in force |
| `US-CA` | CCPA / CPRA | California Privacy Protection Agency | 45 days | 30 days | 16 | in force |
| `CA` | PIPEDA | Office of the Privacy Commissioner of Canada (OPC) | 30 days | none fixed | 13 | in force |
| `CA-QC` | Quebec Law 25 (private sector act) | Commission d'accès à l'information du Québec (CAI) | 30 days | none fixed | 14 | in force |
| `BR` | LGPD | Agência Nacional de Proteção de Dados (ANPD) | 15 days | 3 business days | 12 | in force |

All 27 EU member states have their own record, inheriting the GDPR baseline with their national authority and digital age of consent (GDPR Art. 8): `AT` 14, `BE` 13, `BG` 14, `CY` 14, `CZ` 15, `DE` 16, `DK` 15, `EE` 13, `ES` 14, `FI` 13, `FR` 15, `GR` 15, `HR` 16, `HU` 16, `IE` 16, `IT` 14, `LT` 14, `LU` 16, `LV` 13, `MT` 13, `NL` 16, `PL` 16, `PT` 13, `RO` 16, `SE` 13, `SI` 15, `SK` 16.

**Phase 2: APAC, Middle East and Africa**

| Code | Law | Regulator | DSAR | Breach | Children | Status |
|---|---|---|---|---|---|---|
| `CN` | PIPL, Data Security Law, Cybersecurity Law | Cyberspace Administration of China (CAC) | none fixed | 1 hour | 14 | in force |
| `IN` | DPDP Act 2023 + DPDP Rules 2025 | Data Protection Board of India (DPB) | 90 days | 72 hours | 18 | from 2027-05-13 |
| `JP` | APPI | Personal Information Protection Commission (PPC) | none fixed | none fixed | 16 | in force |
| `KR` | PIPA | Personal Information Protection Commission (PIPC) | 10 days | 72 hours | 14 | in force |
| `SG` | PDPA | Personal Data Protection Commission (PDPC) | 30 days | 3 days | 13 | in force |
| `AU` | Privacy Act 1988 | Office of the Australian Information Commissioner (OAIC) | 30 days | none fixed | 15 | in force |
| `ZA` | POPIA | Information Regulator (South Africa) (IRSA) | 30 days | none fixed | 18 | in force |
| `AE` | UAE PDPL (Federal Decree-Law 45/2021) | UAE Data Office | none fixed | none fixed | — | in force |
| `AE-DIFC` | DIFC Data Protection Law 2020 | Commissioner of Data Protection (DIFC Commissioner) | 1 month | none fixed | — | in force |
| `AE-ADGM` | ADGM Data Protection Regulations 2021 | Office of Data Protection | 2 months | 72 hours | — | in force |
| `SA` | Saudi PDPL | Saudi Data and Artificial Intelligence Authority (SDAIA) | 30 days | 72 hours | — | in force |

**Phase 3: US state privacy laws** (25 states, with California above)

| Code | Law | In force | Honor GPC | Sensitive data | DSAR | Breach |
|---|---|---|---|---|---|---|
| `US-AL` | Alabama Personal Data Protection Act | from 2027-05-01 | no | opt-in | 45 days | 45 days |
| `US-CO` | Colorado Privacy Act | 2023-07-01 | yes | opt-in | 45 days | 30 days |
| `US-CT` | Connecticut Data Privacy Act | 2023-07-01 | yes | opt-in | 45 days | 60 days |
| `US-DE` | Delaware Personal Data Privacy Act | 2025-01-01 | yes | opt-in | 45 days | 60 days |
| `US-FL` | Florida Digital Bill of Rights | 2024-07-01 | no | opt-in | 45 days | 30 days |
| `US-IA` | Iowa Consumer Data Protection Act | 2025-01-01 | no | opt-out | 90 days | none fixed |
| `US-IN` | Indiana Consumer Data Protection Act | 2026-01-01 | no | opt-in | 45 days | 45 days |
| `US-KY` | Kentucky Consumer Data Protection Act | 2026-01-01 | no | opt-in | 45 days | none fixed |
| `US-LA` | Louisiana Data Privacy Act | from 2027-01-01 | no | opt-in | 45 days | 60 days |
| `US-MD` | Maryland Online Data Privacy Act | 2025-10-01 | no | opt-in | 45 days | 45 days |
| `US-MN` | Minnesota Consumer Data Privacy Act | 2025-07-31 | yes | opt-in | 45 days | none fixed |
| `US-MT` | Montana Consumer Data Privacy Act | 2024-10-01 | yes | opt-in | 45 days | none fixed |
| `US-NE` | Nebraska Data Privacy Act | 2025-01-01 | yes | opt-in | 45 days | none fixed |
| `US-NH` | New Hampshire Data Privacy Act | 2025-01-01 | yes | opt-in | 45 days | none fixed |
| `US-NJ` | New Jersey Data Privacy Act | 2025-01-15 | yes | opt-in | 45 days | none fixed |
| `US-NY` | SHIELD Act | 2019-10-23 | no | notice | none fixed | none fixed |
| `US-OK` | Oklahoma consumer data privacy act | from 2027-01-01 | no | opt-in | 45 days | none fixed |
| `US-OR` | Oregon Consumer Privacy Act | 2024-07-01 | yes | opt-in | 45 days | 45 days |
| `US-RI` | Rhode Island Data Transparency and Privacy Protection Act | 2026-01-01 | no | opt-in | 45 days | none fixed |
| `US-TN` | Tennessee Information Protection Act | 2025-07-01 | no | opt-in | 45 days | none fixed |
| `US-TX` | Texas Data Privacy and Security Act | 2024-07-01 | yes | opt-in | 45 days | 30 days |
| `US-UT` | Utah Consumer Privacy Act | 2023-12-31 | no | opt-out | 45 days | none fixed |
| `US-VA` | Virginia Consumer Data Protection Act | 2023-01-01 | no | opt-in | 45 days | none fixed |
| `US-VT` | Vermont Data Privacy and Online Surveillance Act | from 2028-01-01 | yes | opt-in | 45 days | 14 business days |

Values are as of the registry's `last_updated` date (2026-12-04). Each record was checked against its official sources on its `last_verified` date. Where a portal blocked automated access or a point could only be confirmed from secondary sources, the data file's `open_questions` list says so (128 in total): read them before relying on those fields, and send corrections with the registry correction form.

## How codes are resolved

| You pass | You get |
|---|---|
| A code with a record (`GB`, `DE`, `US-CA`, `CA-QC`, `AE-DIFC`) | That record |
| `UK`, `EL`, lowercase, `us_ca` | The same as `GB`, `GR`, `US-CA` |
| A canonical ID (`PRIVACY:US-CA`, `PRIVACY:US-CA:DSAR`) | The record the ID names (`US-CA`) |
| A law name (`GDPR`, `UK GDPR`, `CCPA`, `CPRA`, `LGPD`, `PIPL`, `DPDP`, `DIFC`, `ADGM`) | The same as `EU`, `GB`, `US-CA`, `US-CA`, `BR`, `CN`, `IN`, `AE-DIFC`, `AE-ADGM` |
| A member state written with its union (`EU-DE`) | The same as `DE` |
| `US` | `needs_subnational_resolution` with the 25 state options, as IDs (`PRIVACY:US-CA`), and the federal sectoral baseline (`US-FEDERAL`): the assistant asks which state applies. A `search_privacy_rules` result gives the `US-FEDERAL` values with `"needs_subnational_resolution": true` (since 0.2.1). The transfer check gives the federal verdict without it, in the short result and (since 0.2.2) the full one, because the transfer rules are the same in every state |
| A US state without a record (`US-WY`) | `US-FEDERAL`, with a note that the state's data breach notification statute still applies. A `search_privacy_rules` result has `"resolved_via": "parent"` instead of the note (since 0.2.3) |
| A Canadian province without a record (`CA-ON`) | `CA` (PIPEDA), with a note (`"resolved_via": "parent"` in a search result) |
| `CA-AB` or `CA-BC` | `CA` as a baseline, with a note that the province has its own private-sector law the registry does not cover yet (`"resolved_via": "parent"` and `"own_law_not_covered": true` in a search result; `"own_law_not_covered": true` in the short transfer verdict, since 0.2.4) |
| A country without a record (`MX`, `NO`) | The EU GDPR baseline as the high-water mark, with `fallback_applied: true` (`fallback: true` in the short search and transfer results) so the assistant says it is not local law |

`CA` is Canada; California is `US-CA`.

Every record has a canonical ID, `PRIVACY:<code>` (`PRIVACY:US-CA`), and every rule in it `PRIVACY:<code>:<RULE>` (`PRIVACY:US-CA:BREACH_NOTIFY`). Results carry the ID of the record that answered in `id`, so `PRIVACY:EU` for `MX` and `PRIVACY:US-FEDERAL` for `US-WY`. The rules are listed in the [Tools Reference](Tools-Reference#search_privacy_rules).

**EU member states** inherit every field from the `EU` record and override what national law changes: the supervisory authority, the GDPR Art. 8 digital age of consent, Germany's DPO threshold, France's and Italy's rules for analytics cookies, and Denmark's and Estonia's court-imposed fines.

**Not in force yet:** India's DPDP duties (from 2027-05-13) and the Oklahoma, Louisiana, Alabama and Vermont laws have `status: enacted_not_yet_effective`. The tools return their rules with that status, so plan for them without treating them as current law.

## Data categories

`get_jurisdiction_compliance`, `evaluate_cross_border_transfer` and `compare_jurisdictions` take a `data_category`:

- `standard`: ordinary personal data. The answer adds the consent model and whether a lawful basis is required.
- `sensitive`: health, biometric, precise location and the other categories each law defines. The answer adds the consent rule for sensitive data (`explicit-opt-in`, `opt-in`, `opt-out` or `notice`) and what counts as sensitive there. Transfers of sensitive data get one risk level higher, and some are prohibited outright.
- `children`: the age below which a child's data needs parental or opt-in consent, with the tiers explained.

## Consent profiles

`get_consent_requirements` starts from one of four profiles and applies the jurisdiction's own overrides on top:

| Profile | Used by | In short |
|---|---|---|
| `gdpr_eprivacy` | The EU and member states, the UK, Brazil, DIFC, Saudi Arabia | Consent before analytics and advertising cookies; AI training needs a lawful basis and an easy way to object |
| `opt_in_consent` | China, India, Korea, Quebec, UAE (federal) | Consent before analytics, advertising and AI training |
| `us_state_opt_out` | The US state laws, except New York | No consent for analytics; an opt-out link for sale and targeted advertising; GPC where the state requires it |
| `notice_opt_out` | US federal, New York, Canada, Switzerland, Japan, Singapore, Australia, South Africa, ADGM | A clear notice, and an opt-out for direct marketing |

Overrides cover the real differences: the UK's opt-out for first-party statistics cookies since 2026-02-05, France's CNIL audience-measurement exemption, Switzerland's opt-out for every non-essential cookie, and the states that require GPC.

## Where the values come from

Each group of jurisdictions was compiled from legislation portals, official gazettes and regulator sites, with law-firm and IAPP trackers only as support, then reviewed before release. Every record lists the URLs used in `sources` and the date in `last_verified`.

Where a portal blocked automated access, or a point could only be confirmed from a secondary source, the data file says so in its `open_questions`:

| Data file | Records | Open questions |
|---|---|---|
| `europe.json` (EU, UK, Switzerland) | 3 | 10 |
| `eu_member_states.json` | 27 | 24 |
| `americas.json` (US federal, California, Canada, Quebec, Brazil) | 5 | 19 |
| `us_states.json` | 24 | 36 |
| `apac.json` | 6 | 20 |
| `mea.json` | 5 | 19 |

Read the open questions before relying on those fields, and send a correction with an official source if you can settle one: see [Contributing](Contributing).
