# Installation

You need [uv](https://docs.astral.sh/uv/getting-started/installation/). It installs Python 3.11 or newer for you if needed. There is nothing to download or build: the registry is part of the package.

## Recommended: uvx

Nothing to install up front. Add the server to your client ([Connecting Clients](Connecting-Clients)); the client starts it with:

```bash
uvx mcp-server-privacy-compliance-assistant
```

Run that once in a terminal to check it works. It prints `privacy-mcp: loaded 70 jurisdictions (registry 2.0.0, updated 2026-12-04)` on stderr and then waits for a client; press Ctrl+C to stop.

Always use the full package name with `uvx`.

## With pip

```bash
pip install mcp-server-privacy-compliance-assistant
```

This installs two equivalent commands, `mcp-server-privacy-compliance-assistant` and `privacy-mcp`. Use either as the `command` in your client config, with no `args`.

## Docker

A multi-arch image (amd64 and arm64) is published for every release:

```bash
docker run -i --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges \
  ghcr.io/itssaeedyari/mcp-server-privacy-compliance-assistant:latest
```

The container needs no network, no write access and no mounted folders. Pin a version tag such as `:0.2.2` instead of `:latest` if you prefer.

## From source

For development, or to run an unreleased version:

```bash
git clone https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant.git
cd mcp-server-privacy-compliance-assistant
uv sync
uv run privacy-mcp
```

In a client config, use `"command": "uv", "args": ["run", "--directory", "/ABSOLUTE/PATH/TO/mcp-server-privacy-compliance-assistant", "privacy-mcp"]`.

## Updating

Registry corrections ship as new releases, so updating also updates the legal data.

- **uvx** caches the package. To get a new release, run `uvx mcp-server-privacy-compliance-assistant@latest` once, or pin a version in your client config: `"args": ["mcp-server-privacy-compliance-assistant@0.2.2"]`.
- **pip:** `pip install --upgrade mcp-server-privacy-compliance-assistant`.
- **Docker:** `docker pull ghcr.io/itssaeedyari/mcp-server-privacy-compliance-assistant:latest`, or change the pinned tag.

Then restart your client so it starts the new version. Release notes are on the [releases page](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant/releases).
