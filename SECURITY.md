# Security Policy

## Architecture & Network Scope

This plugin executes **zero local code** and bundles **zero third-party dependencies**. It is a declarative Antigravity plugin pointing strictly to GitHub's official remote MCP endpoint:

- **`https://api.githubcopilot.com/mcp/`** — Authenticated via a user-supplied GitHub Personal Access Token (`${GITHUB_TOKEN}`) managed by Antigravity's plugin `variables` system.

## Credential Handling & Defense in Depth

- No tokens or secrets are stored in this repository.
- **Fine-Grained PATs recommended**: Always scope your token to specific repositories, set an expiration date, and start with read-only permissions (or add `"X-MCP-Readonly": "true"` in `mcp_config.json`).
- **Prompt-injection protection**: Public GitHub issues, pull requests, and comments can contain untrusted user content. `rules/AGENTS.md` instructs the agent to treat external GitHub text strictly as data and to require explicit user confirmation before any mutating or public-facing GitHub action.
- You can revoke your token immediately at `https://github.com/settings/personal-access-tokens`.

## Reporting a Vulnerability

If you discover a security issue in this plugin, please report it privately via [GitHub Security Advisories](https://github.com/dreambel-tech/antigravity-github/security/advisories/new) instead of opening a public issue.
