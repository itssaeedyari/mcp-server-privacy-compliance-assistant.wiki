# Contributing

Registry corrections with an official source are the most valuable contribution: a law changes, a regulator issues a new rule, a deadline moves. The full guide is [CONTRIBUTING.md](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/blob/main/CONTRIBUTING.md); this page is the short version.

## How a change gets in

The project follows gitflow. `main` holds released versions and `develop` is where new work comes together. Both are protected: every change goes in through a pull request into `develop`, and CI (`test (3.11)` and `test (3.13)`) must pass.

1. **Open an issue** with the [registry correction, bug report or feature request form](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/issues/new/choose). The correction form asks for the jurisdiction code, the field, the current and correct values, an official source and the date the change takes effect.
2. **Agree on the approach** in the issue, especially for a new jurisdiction.
3. **Fork, branch from `develop`** (`registry/<issue>-<code>` for a correction, `feature/<issue>-<name>` or `fix/<issue>-<name>` otherwise), make the change and run the checks.
4. **Open a pull request into `develop`** and write `Closes #<issue>` in it. A maintainer reviews and squash-merges it; it ships to `main` with the next release.

## The content rules

- **Every value needs an official source:** the legislation portal, official gazette or regulator page that states it, in the record's `sources`. Trackers can support a change but not replace the official source.
- **`last_verified` is a promise:** set it to the date you checked the record, and bump `last_updated` in `meta.json` in the same pull request.
- **Your own words:** notes paraphrase the rule in a sentence or two; no long passages from statutes, guidance or articles.
- **Deadlines as the law states them:** record a deadline in the law's own unit (`hours`, `days`, `business days` or `months`) and never convert it: 30 days, not 720 hours; 3 business days, not 72 hours; one month, not 30 days. When a law sets several deadlines, record the one that starts at discovery or receipt and explain the others in the notes; do not add deadlines together. The note beside a deadline must name the same period in the same unit.
- **Not in force yet?** Say so in the notes with the date, rather than changing the value early.
- **No real personal data or secrets** anywhere.
- **Keep it advisory:** never remove the `advisory_only` flag or the disclaimer.

## Quick start for contributors

```bash
git clone https://github.com/<your-username>/mcp-server-privacy-compliance-assistant.git
cd mcp-server-privacy-compliance-assistant
uv sync --all-extras
uv run ruff check .
uv run pytest
```

`tests/test_registry_data.py` checks every record you touch: fields, values, sources, dates, consent overrides, transfer references, and that each deadline is stated in its own note.

If you change `search_privacy_rules` or `evaluate_cross_border_transfer`, also run `uv run python benchmark_mcp.py`. It checks their short results against three targets: canonical IDs only, at most 120 estimated tokens for a 3-result search, and a warm 95th percentile of 15 ms or less.

## Correcting a record, in short

1. Find the record in `src/privacy_mcp/data/jurisdictions/` (EU member states are in `eu_member_states.json`, US states in `us_states.json`).
2. Change the value and its notes, add the official source to `sources`, set `last_verified`. A deadline (`dsar_deadline`, `breach_deadline`) is `{"value": 45, "unit": "days"}`, or `null` when the law sets no fixed period.
3. Bump `last_updated` in `src/privacy_mcp/data/meta.json`.
4. If your change settles one of the file's `open_questions`, remove that entry.

## Updating the demo GIF

If your change alters what the README tour shows, re-render it and commit the new `docs/demo.gif`:

```bash
uv run python scripts/make_demo_gif.py
```

It needs the DejaVu Sans Mono font. Every value in the tour comes from a real call to the tools.
