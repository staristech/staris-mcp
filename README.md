# Staris MCP for Grok Build

This repository is the [Grok Build Marketplace](https://cursor.com/marketplace) plugin that runs the published [`@starisai/mcp`](https://www.npmjs.com/package/@starisai/mcp) server on your machine. The agent connects over stdio, talks to the Staris API with your Personal Access Token (PAT), and writes assessment results under `.staris/` in the project folder you have open.

You need an existing Staris customer account. Marketplace reviewers can request access at https://app.staris.ai/register or by emailing [support@staris.tech](mailto:support@staris.tech).

Product information: [staris.ai](https://staris.ai) and [staris.tech/integrations](https://staris.tech/integrations).

**Privacy:** [staris.tech/privacy-policy](https://staris.tech/privacy-policy)  
**Terms:** [staris.tech/terms-of-service](https://staris.tech/terms-of-service)

## What it does

With a saved PAT, an agent in Grok Build can:

- Confirm which Staris organization your token belongs to
- Upload the open project folder and start a security assessment
- Check progress, cancel a run, and download the report
- Save findings, fix diffs, and Playwright reproductions under `.staris/`
- Ask Staris for a ranked remediation plan after an assessment completes
- Run a downloaded Playwright reproduction against a URL you choose

## Requirements

- Node.js **18.17** or later (`npx` must be on your `PATH`)
- A Staris PAT from Staris Workbench with the **`MANAGE_TEAM_PROJECTS`** (TeamAdmin) permission

## Install

Install **Staris MCP** from the Grok Build Marketplace. The plugin starts `npx -y @starisai/mcp` locally; it does not pin an npm version, so you always get the latest published `@starisai/mcp` that satisfies the registry.

## Create a token

An **OrganizationAdmin**, signed in to Staris Workbench, creates the token:

1. Open **Admin → Organizations → [your organization] → Settings**. Under **Personal Access Tokens**, confirm **Allow Personal Access Tokens** is on. If it is off, turn it on and click **Save changes**.
2. Open **Personal Access Tokens**.
3. Click **Create token**.
4. Name the token and leave **Initial org role** as **OrganizationMember**.
5. Under **Additional roles**, click **Add role**, choose **TeamAdmin**, and select a team.
6. Click **Create token** and copy the value. It is shown only once.

**TeamAdmin** on that team includes `MANAGE_TEAM_PROJECTS`, which this server requires. See [PATs and SSO](https://app.staris.ai/workbench/docs/administration/pats-and-sso) for revocation, expiration, and the rest of the role model.

## Add your token

**Browser (first tool call in Grok Build):** When no PAT is saved yet, the first Staris tool call offers a link to a short-lived page on this machine (`127.0.0.1`). Paste your PAT there. The token is sent only in the form POST to that local page and is saved in `~/.staris/config.json`. It is not passed through Grok Build or agent chat. If a token is already in **`STARIS_API_TOKEN`** or **`~/.staris/config.json`**, no page is shown.

**Terminal fallback:** If your host cannot open the browser page, or you prefer a shell prompt, run once in a terminal (paste at the hidden prompt, not in chat):

```bash
npx -y @starisai/mcp setup
```

Either path writes `token` into `~/.staris/config.json` (`%USERPROFILE%\.staris\config.json` on Windows), sets mode `0600`, merges with any other configuration entries already in that file, and checks the token against the API.

**Manual alternative:** put the token in `~/.staris/config.json` yourself:

```json
{
  "token": "<your PAT>"
}
```

If your token has access to more than one team, also set `"teamId"` in the same file (see [Configuration](#configuration)).

## Use it in Grok Build

After install, ask the agent in plain language. To confirm the token, ask which Staris organization it belongs to. Then ask it to assess the folder you have open.

1. **Assess this folder.** "Run a Staris security assessment on this workspace." The agent uploads the folder and starts the assessment. That creates a new Staris project and clears this folder's previous results under `.staris/`. Assessments are long-running: **ingest** alone is often several minutes on small repos (15+ minutes is normal) and can take **hours** on large ones. **Discovery, validation, review, and report** run after ingest and may each take hours; a full run is commonly tens of minutes to many hours. The agent should poll until status is complete, failed, cancelled, or waiting on a gate.
2. **Stop or fetch the report.** "Cancel the Staris assessment" stops a run that is still going. "Download the Staris report" saves the report under `.staris/reports/` when one exists.
3. **Read what it found.** "List the Staris findings and their remediations." Fixes are saved as diffs under `.staris/patches/`. Playwright reproductions are saved under `.staris/repros/` when Staris produced them.
4. **Ranked remediation plan.** After a complete assessment, ask for a remediation plan. This groups findings into common root causes and ranks them based on severity.
5. **Run a reproduction locally.** "Run the Playwright repro for this finding against http://127.0.0.1:3000." The URL is only for this run on your machine.
6. **Apply fixes.** Most agents can edit your project from the remediations in step 3 or the ranked actions from step 4 — for example, "Apply the remediations for the SQL injection and IDOR findings," or "Fix all the P0's and P1's from the remediation plan." Review the diff before you keep changes.

### Which folder it assesses

Tools that read or write a project take a required `workspacePath`: the absolute path of the project root. The agent uses the folder you have open in Grok Build.

**`/` and your home directory are always refused** as a project root. **`workspacePath` must not be a symbolic link** — pass the real directory path (for example what `realpath` or `readlink -f` prints). Symlinks are rejected so confinement checks and `.staris/` writes target one canonical folder.

## macOS: `spawn npx ENOENT`

If the MCP log shows `spawn npx ENOENT`, Grok Build did not inherit your shell `PATH` (common with nvm, fnm, or Homebrew Node). Add or merge a user entry in **`~/.cursor/mcp.json`** with `"command"` set to the absolute path from `which npx` in your terminal:

```json
{
  "mcpServers": {
    "staris-mcp": {
      "command": "/absolute/path/to/npx",
      "args": ["-y", "@starisai/mcp"]
    }
  }
}
```

## Configuration

`~/.staris/config.json` holds these settings. Environment variables on the MCP server entry override file values when set.

| Environment variable | `config.json` key | Purpose |
| -------------------- | ----------------- | ------- |
| `STARIS_API_TOKEN` | `token` | Your PAT. Required |
| `STARIS_TEAM_ID` | `teamId` | Team for new projects when your token has more than one team |
| `STARIS_REPRO_BASE_URL` | `reproBaseUrl` | Default URL for `run_playwright_repro` on your machine |
| `STARIS_MCP_ALLOWED_ROOTS` | none | Optional colon- or semicolon-separated list of directories the server may assess |

## Files it writes

All under `.staris/` in the project folder:

| Path | Contents |
| ---- | -------- |
| `project.json` | Which Staris project this folder is bound to |
| `assessment.json` | The current or last assessment |
| `findings.json` | Findings for that assessment |
| `patches/` | Fix diffs |
| `repros/` | Playwright reproduction specs |
| `reports/` | Downloaded assessment reports |
| `run.lock` | Present only while a run is starting |

The server also creates `.staris/.gitignore` so git ignores the whole folder.

## Support

Questions and reviewer access: [support@staris.tech](mailto:support@staris.tech).

## License

MIT. See [LICENSE](LICENSE).