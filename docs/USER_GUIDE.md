# User Guide

[English](USER_GUIDE.md) | [Русский](USER_GUIDE.ru.md)

## 1. Prepare Software and Access

Install Node.js 22 or newer and Codex with MCP support. In PowerShell, verify `node --version` and `npm.cmd --version`. In other shells, `npm` is typically used instead of `npm.cmd`.

Install the Antigravity CLI following the [official Google documentation](https://www.antigravity.google/docs/cli/install/). Launch `agy` and sign in to a Google account with an eligible Google AI Pro subscription. Browser sign-in is performed by you; do not share passwords, cookies, login codes, or OAuth files in chat.

On Windows, the default CLI executable path is `~/AppData/Local/agy/bin/agy.exe`. If the `agy` command is not found in your PATH:

```powershell
& "$env:LOCALAPPDATA\agy\bin\agy.exe" models
```

Use `agy --help` to check support for session-only `--settings`. Then use `agy models` to find the Gemini identifiers available to your signed-in account.

Gemini access specifically uses the Google AI Pro subscription's included Antigravity CLI quota with `useG1Credits=false`, no Gemini API backend, no overage credits/purchases, and no automatic paid fallback. Account and model availability is determined by Google, not by the bridge. You do not need to obtain a Gemini API key.

Google and TypeSafe subscriptions are separate services. Obtain an API key in your own TypeSafe account. Jev uses a separate TypeSafe account, key, and quota, not Google AI Pro. This bridge does not provide a free Jev tier and does not manage your TypeSafe billing.

## 2. Unpack or Clone the Repository

Place the folder in its permanent location: Codex will run the server from this path. Open a terminal in that folder:

```powershell
npm.cmd ci --ignore-scripts
node setup.mjs
```

`setup.mjs` creates `settings.json` and the `.secrets` directory. It does not overwrite existing configurations. Save your TypeSafe API key as a single line in `.secrets/TYPESAFE_API_KEY` using a local editor. Do not put the key into commands, terminal history, chat, or `settings.json`.

Alternatively, set the `TYPESAFE_API_KEY` environment variable inherited by the Codex process; it takes precedence over the key file. Updating the environment may require restarting the application.

## 3. Configure Local Paths

Edit `settings.json` while preserving valid JSON syntax. Forward slashes (`/`) work cleanly across platforms.

| Field | Description |
| --- | --- |
| `keyFile` | Path to the TypeSafe key file; default is `.secrets/TYPESAFE_API_KEY` |
| `sourceRoots` | Array of directories from which files may be explicitly selected. `.` allows only this repository directory |
| `geminiEntry` | Full path to the `agy` executable; `~/` prefix is supported |
| `geminiModel` | The Low model identifier from `agy models`, replacing `CHOOSE_AVAILABLE_GEMINI_MODEL` |
| `geminiModelByEffort` | Optional routing with account-available model identifiers for `medium`, `high`, and optionally `xhigh` |
| `jevModel` | Default is `jev-latest` |
| `runtimeDirectory` | Local CLI working directory; default is `.runtime` |
| `geminiTimeoutSeconds` | 10 to 180 seconds |
| `jevTimeoutSeconds` | 5 to 45 seconds per attempt |

Relative paths resolve from the repository folder. `~/` expands to the current user's home directory. Environment variables such as `%USERPROFILE%` do not expand inside JSON. Add specific project folders to `sourceRoots` rather than entire drives or home directories. An empty array permits tasks with inline prompt text only.

`settings.json` remains local only. Git tracks the template `settings.example.json`. The Antigravity CLI profile path is resolved automatically: `~/.gemini/antigravity-cli/settings.json`. The bridge does not support external API provider backends.

### Gemini 4 Hydrogen example

If `agy models` lists these identifiers, merge the following fields into your existing `settings.json`. Keep the other fields from your installation. [Antigravity model identifiers](https://antigravity.google/docs/cli/headless/#select-a-model-effort-or-agent)

```json
{
  "geminiModel": "gemini-4-hydrogen-low",
  "geminiModelByEffort": {
    "medium": "gemini-4-hydrogen-medium",
    "high": "gemini-4-hydrogen-high",
    "xhigh": "gemini-4-hydrogen-xhigh"
  }
}
```

If your account offers a different set of models, use its model IDs. For Low-only operation, configure just `geminiModel`. For automatic routing, include both `medium` and `high` in `geminiModelByEffort`. When `xhigh` is omitted, an automatic XHigh choice uses High. An explicit request for an unconfigured level returns an error.

## 4. Verify and Register the Server

```powershell
npm.cmd test
node smoke.mjs --local-only
node install.mjs
```

These commands run offline. The smoke test starts a fresh MCP process and reports `gemini_installed`, `subscription_only_enforced`, `gemini_local_issues` and `gemini_models_by_effort`. For account sign-in, model access and quota, use Antigravity CLI or a live smoke test after setup.

Review the dry-run plan generated by `install.mjs`. To apply changes:

```powershell
node install.mjs --apply
```

The installer updates three files:

1. `~/.codex/config.toml` — registers the `gemini-jev` MCP server (or within `CODEX_HOME`).
2. `~/.codex/AGENTS.md` — appends the delimited delegation rules block.
3. `~/.gemini/antigravity-cli/settings.json` — sets `useG1Credits=false`, removes third-party API providers, and restricts built-in tools (disabling file read/write, terminal execution, web access, and external MCP).

**The Antigravity profile restriction applies across the entire global Antigravity CLI profile**, including manual interactive CLI sessions. The standalone Antigravity IDE application is not modified. When modifying existing configuration files, backup copies with the `.before-gemini-jev-...` suffix are created. These backups may contain personal settings; do not publish them.

Restart Codex. The server registers `bridge_status`, `delegate_task`, and `jev_evaluate`. If the Codex CLI is installed, verify the registration with `codex mcp get gemini-jev`.

## 5. Perform a Live Verification

For an end-to-end check after setup, run this command.

```powershell
node smoke.mjs
```

The test sends a synthetic task through Gemini and Jev, then verifies that an identical request is served from cache. Use `node smoke.mjs --jev-only` to isolate Jev connectivity. **Live tests contact the services and use their quotas.** For offline verification, use `node smoke.mjs --local-only`.

Gemini pauses when the included Google AI Pro quota runs out. Wait for Google's reset before retrying. If authentication fails, sign in again before running a test. Every bridge invocation uses `useG1Credits=false`. [Antigravity credits](https://www.antigravity.google/docs/cli/credits/)

## 6. Using in Tasks

For example, instruct Codex: "Have Gemini draft documentation for these two files. Then have Jev verify that all public functions are documented without unverified features. Review the output, apply the changes, and run the tests."

`delegate_task` uses `reasoning_effort: "auto"` by default. To pin an effort for one task, use the corresponding configured value, such as `"high"`. The response reports the selected CLI model and effort in `gemini_stats.model` and `gemini_stats.reasoning_effort`. [How routing and caching work](PERFORMANCE.md)

Gemini receives only the provided prompt context and explicitly selected files. It returns a draft or patch; Codex reads the relevant sections, applies edits, and executes project test suites. Jev can validate outputs from either assistant. Detailed execution outputs are written to `results/`, which is ignored by Git.

Per-task source limits permit up to 20 text files, a maximum of 200 KB per file, and a total limit of 600 KB. Do not include secrets within prompt task text: filename filtering cannot detect credentials embedded in raw source code.

## Performance and Smaller Context

Use `source_selections` to send relevant inclusive line ranges. For delegation, `review_context` replaces drafting context only for Jev; `review_evidence` maps each criterion to selected source indices. The default response is compact; full draft/review artifacts are linked. Successful exact requests are cached for 10 minutes in memory, and cache hits report no new usage. See [parameters, limits and examples](PERFORMANCE.md).

The bridge passes `useG1Credits=false` as a session-only CLI setting. Antigravity can omit the default from its profile. Explicitly enabled credits, custom providers and missing tool restrictions block delegation. `bridge_status` reports local blockers in `gemini_local_issues` without launching the CLI.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `settings.json is missing` | Run `node setup.mjs` and configure the file |
| `gemini_installed=false` or executable missing at `geminiEntry` | Check the executable path in `settings.json`. If the CLI is absent, reinstall it using Google's instructions |
| The CLI rejects `--settings` | Update Antigravity CLI to a release that supports session-only settings |
| Model unselected or unavailable | Check `agy models` and update the model identifier for the reported effort level |
| `useG1Credits must be false` | Check the CLI profile. Inspect `install.mjs`, then run `install.mjs --apply` to restore restrictions |
| `helper tool restrictions have changed` | Restore CLI profile restrictions using the installer; do not bypass validation |
| Antigravity authentication error | Sign in manually in the Antigravity CLI, then rerun a single test |
| TypeSafe HTTP 401/403 | Verify your API key and account access without printing the key in the console |
| TypeSafe HTTP 429 / Gemini quota exhausted | Wait for quota refresh; no paid overage fallback is supported |
| File outside allowed roots | Add the target directory to `sourceRoots` and restart MCP/Codex |
| Jev returns `insufficient` or error | Codex must independently review the output; do not treat it as verified by Jev |
| MCP server missing after installation | Restart Codex, verify the installation plan, check paths, and inspect npm dependencies |
| Codex shows an old model or omits `gemini_models_by_effort` | Compare with `node smoke.mjs --local-only` in the bridge directory. If the fresh process shows the new configuration, restart Codex |

## Update and Uninstall

In a Git checkout, review local source edits and update with `git pull --ff-only`. For an archive installation, replace the source files with those from the updated distribution. Keep your local `settings.json` and credential file. To switch an existing installation to Hydrogen routing, update the model fields in that local file using the [example above](#gemini-4-hydrogen-example).

Run `npm.cmd ci --ignore-scripts`, `npm.cmd test` and `node smoke.mjs --local-only`, then restart Codex. Run the installer again if you moved the bridge directory or need to restore Antigravity profile restrictions.

To uninstall:

1. Close active sessions using the bridge.
2. Remove only the blocks delimited by `BEGIN GEMINI-JEV BRIDGE` and `END GEMINI-JEV BRIDGE` from `~/.codex/config.toml` and `~/.codex/AGENTS.md`.
3. Restore desired Antigravity CLI configuration values in `~/.gemini/antigravity-cli/settings.json` from the `.before-gemini-jev-...` backup file, taking into account any newer modifications. Compare files before overwriting to avoid losing subsequent changes.
4. Restart Codex.
5. Remove the bridge directory once its results are no longer needed.
