# Jurisdictions and Coverage

The registry has 70 jurisdictions, in three phases. Every value below is read from the bundled registry, as of its `last_updated` date; the tools return the full record with notes and sources.

## Coverage

**Phase 1: Core markets**

| Code | Law | Regulator | DSAR | Breach (regulator) | Children | Status |
|---|---|---|---|---|---|---|
| `EU` | GDPR + ePrivacy Directive | National authorities, EDPB | 30 days | 72 h | 16 | in force |
| `GB` | UK GDPR, DPA 2018 (as amended by the DUAA 2025), PECR | Information Commission | 30 days | 72 h | 13 | in force |
| `CH` | FADP (nDSG) | Federal Data Protection and Information Commissioner (FDPIC) | 30 days | none fixed | — | in force |
| `US-FEDERAL` | HIPAA, COPPA, GLBA, FERPA, FTC Act §5, DOJ bulk data rule, PADFA | Federal Trade Commission | 30 days | 60 days | 13 | in force |
| `US-CA` | CCPA / CPRA | California Privacy Protection Agency | 45 days | 45 days | 16 | in force |
| `CA` | PIPEDA | Office of the Privacy Commissioner of Canada (OPC) | 30 days | none fixed | 13 | in force |
| `CA-QC` | Quebec Law 25 (private sector act) | Commission d'accès à l'information du Québec (CAI) | 30 days | none fixed | 14 | in force |
| `BR` | LGPD | Agência Nacional de Proteção de Dados (ANPD) | 15 days | 72 h | 12 | in force |

All 27 EU member states have their own record, inheriting the GDPR baseline with their national authority and digital age of consent (GDPR Art. 8): `AT` 14, `BE` 13, `BG` 14, `CY` 14, `CZ` 15, `DE` 16, `DK` 15, `EE` 13, `ES` 14, `FI` 13, `FR` 15, `GR` 15, `HR` 16, `HU` 16, `IE` 16, `IT` 14, `LT` 14, `LU` 16, `LV` 13, `MT` 13, `NL` 16, `PL` 16, `PT` 13, `RO` 16, `SE` 13, `SI` 15, `SK` 16.

**Phase 2: APAC, Middle East and Africa**

| Code | Law | Regulator | DSAR | Breach (regulator) | Children | Status |
|---|---|---|---|---|---|---|
| `CN` | PIPL, Data Security Law, Cybersecurity Law | Cyberspace Administration of China (CAC) | none fixed | 1 h | 14 | in force |
| `IN` | DPDP Act 2023 + DPDP Rules 2025 | Data Protection Board of India (DPB) | 90 days | 72 h | 18 | from 2027-05-13 |
| `JP` | APPI | Personal Information Protection Commission (PPC) | none fixed | none fixed | 16 | in force |
| `KR` | PIPA | Personal Information Protection Commission (PIPC) | 10 days | 72 h | 14 | in force |
| `SG` | PDPA | Personal Data Protection Commission (PDPC) | 30 days | 72 h | 13 | in force |
| `AU` | Privacy Act 1988 | Office of the Australian Information Commissioner (OAIC) | 30 days | none fixed | 15 | in force |
| `ZA` | POPIA | Information Regulator (South Africa) (IRSA) | 30 days | none fixed | 18 | in force |
| `AE` | UAE PDPL (Federal Decree-Law 45/2021) | UAE Data Office | none fixed | none fixed | — | in force |
| `AE-DIFC` | DIFC Data Protection Law 2020 | Commissioner of Data Protection (DIFC Commissioner) | 30 days | none fixed | — | in force |
| `AE-ADGM` | ADGM Data Protection Regulations 2021 | Office of Data Protection | 60 days | 72 h | — | in force |
| `SA` | Saudi PDPL | Saudi Data and Artificial Intelligence Authority (SDAIA) | 30 days | 72 h | — | in force |

**Phase 3: US state privacy laws** (25 states, with California above)

| Code | Law | In force | Honor GPC | Sensitive data | DSAR | Breach (regulator) |
|---|---|---|---|---|---|---|
| `US-AL` | Alabama Personal Data Protection Act | from 2027-05-01 | no | opt-in | 45 days | 45 days |
| `US-CO` | Colorado Privacy Act | 2023-07-01 | yes | opt-in | 45 days | 30 days |
| `US-CT` | Connecticut Data Privacy Act | 2023-07-01 | yes | opt-in | 45 days | 60 days |
| `US-DE` | Delaware Personal Data Privacy Act | 2025-01-01 | yes | opt-in | 45 days | 60 days |
| `US-FL` | Florida Digital Bill of Rights | 2024-07-01 | no | opt-in | 45 days | 30 days |
| `US-IA` | Iowa Consumer Data Protection Act | 2025-01-01 | no | opt-out | 90 days | none fixed |
| `US-IN` | Indiana Consumer Data Protection Act | 2026-01-01 | no | opt-in | 45 days | 45 days |
| `US-KY` | Kentucky Consumer Data Protection Act | 2026-01-01 | no | opt-in | 45 days | none fixed |
| `US-LA` | Louisiana Data Privacy Act | from 2027-01-01 | no | opt-in | 45 days | 70 days |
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
| `US-VT` | Vermont Data Privacy and Online Surveillance Act | from 2028-01-01 | yes | opt-in | 45 days | 14 days |

Values are as of the registry's `last_updated` date (2026-12-02). Each record was checked against its official sources on its `last_verified` date. Where a portal blocked automated access or a point could only be confirmed from secondary sources, the data file's `open_questions` list says so (128 in total): read them before relying on those fields, and send corrections with the registry correction form.

## How codes are resolved

| You pass | You get |
|---|---|
| A code with a record (`GB`, `DE`, `US-CA`, `CA-QC`, `AE-DIFC`) | That record |
| `UK`, `EL`, lowercase, `us_ca` | The same as `GB`, `GR`, `US-CA` |
| `US` | `needs_subnational_resolution` with the 25 state options and the federal sectoral baseline (`US-FEDERAL`): the assistant asks which state applies |
| A US state without a record (`US-WY`) | `US-FEDERAL`, with a note that the state's data breach notification statute still applies |
| A Canadian province without a record (`CA-ON`) | `CA` (PIPEDA), with a note |
| `CA-AB` or `CA-BC` | `CA` as a baseline, with a note that the province has its own private-sector law the registry does not cover yet |
| A country without a record (`MX`, `NO`) | The EU GDPR baseline as the high-water mark, with `fallback_applied: true` so the assistant says it is not local law |

`CA` is Canada; California is `US-CA`.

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
