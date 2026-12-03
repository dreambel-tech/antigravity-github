# GitHub Plugin for Antigravity

> **Unofficial, community-maintained plugin** by [GuenoleK](https://github.com/GuenoleK) ([Dreambel Tech](https://github.com/dreambel-tech)). Not affiliated with or endorsed by GitHub, Inc.

Connect [Google Antigravity](https://antigravity.google) to [GitHub](https://github.com) repositories, pull requests, issues, code search, releases, and GitHub Actions workflow runs through GitHub's official remote MCP server.

## Install

```bash
agy plugin install https://github.com/dreambel-tech/antigravity-github
```

After installation:

1. Create a **Fine-Grained Personal Access Token** at `https://github.com/settings/personal-access-tokens/new`.
   - Select only the repositories you want Antigravity to access.
   - Grant least-privilege permissions (for example, *Read-only* on **Contents**, **Metadata**, **Pull requests**, **Issues**, and **Actions**; add *Read and write* only if you want Antigravity to create issues/PRs after your confirmation).
2. In Antigravity, open **Customizations → Installed → GitHub (Community)**, toggle the plugin on, and paste your `GITHUB_TOKEN` when prompted.

### Optional: Read-Only Mode

To enforce strict server-side read-only access regardless of token scopes, add the `"X-MCP-Readonly": "true"` header inside `mcp_config.json`:

```json
{
  "mcpServers": {
    "mcp": {
      "serverUrl": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}",
        "X-MCP-Readonly": "true"
      },
      "variables": [
        {
          "name": "GITHUB_TOKEN",
          "title": "GitHub Personal Access Token",
          "description": "Fine-grained GitHub Personal Access Token.",
          "link": "https://github.com/settings/personal-access-tokens/new"
        }
      ]
    }
  }
}
```

## What's Included

| Component | Description |
| --- | --- |
| **MCP Server (`github-community_mcp`)** | Connects to GitHub's official hosted Streamable HTTP MCP server (`https://api.githubcopilot.com/mcp/`) using a user-supplied Fine-Grained PAT. |
| **Skill (`/github`)** | Guides PR review, issue triage, cross-repo code search, GitHub Actions CI debugging, and safe mutation practices. |
| **Rules (`rules/AGENTS.md`)** | Requires explicit confirmation before any public or mutating GitHub action, defends against prompt injection from untrusted issue/PR text, and forbids echoing tokens or secrets. |

## Requirements

- [Antigravity](https://antigravity.google) (App, CLI, or IDE)
- A GitHub account and Fine-Grained Personal Access Token
- Zero local runtime dependencies (pure remote HTTPS MCP configuration)

## Example Prompts

- *"Summarize open pull requests and failing CI checks across my repositories"*
- *"Triage open issues in dreambel-tech/my-repo and group them by priority"*
- *"Inspect the latest GitHub Actions failure logs and suggest a fix"*

## Security

See [SECURITY.md](./SECURITY.md) for least-privilege PAT guidance, prompt-injection safeguards, read-only mode, and vulnerability reporting.

## License & Legal Disclaimer

Licensed under the [MIT License](./LICENSE).

- **Trademarks**: "GitHub" and "GitHub Copilot" are trademarks of GitHub, Inc. "Antigravity" is a trademark of Google LLC. All trademarks, service marks, and product names are the property of their respective owners.
- **No Affiliation**: This repository is an independent open-source project and is not affiliated with, endorsed by, sponsored by, or officially supported by GitHub, Inc. or Google LLC.
- **Icon**: The bundled `assets/logo.svg` is an original geometric icon created for this plugin under the MIT License and does not use GitHub's Octocat trademark.
- **Third-Party Terms**: Your use of GitHub's official remote MCP server is subject to GitHub's own Terms of Service and Privacy Policy.
