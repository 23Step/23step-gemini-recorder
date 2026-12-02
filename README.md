# 23step Recorder Extension for Gemini CLI (Archived)

> **Deprecated & archived:** Gemini CLI telemetry recording is now built directly into the official Apache-2.0 [`23step` CLI](https://github.com/23Step/23step), supporting **100% local `23step serve`**, **Self-Hosted Docker (`23Step/23step-server`)**, and **23step Cloud** with full headless browser screenshots, `23step doctor`, `23step pause`, and `23step redact`:
>
> ```bash
> brew install 23step/tap/23step   # or: pip install 23step
> 23step hooks install --global gemini                  # Cloud or self-hosted
> 23step hooks install --global --local-server gemini   # 100% local on 127.0.0.1:8787
> ```
>
> For the zero-hook pure-MCP inspection extension & agent skills, use **[23Step/23step-plugins](https://github.com/23Step/23step-plugins)**:
> ```bash
> gemini extensions install https://github.com/23Step/23step-plugins
> ```

---

Official opt-in telemetry recorder extension for **[23step](https://23step.com)** on **Gemini CLI**. Automatically streams Gemini CLI session telemetry—prompts, model turns, tool calls, and notifications—to `https://api.23step.com/v1/traces` with cross-hook deduplication.

> Looking for the pure-MCP inspection extension (zero hooks) to query recorded runs, screenshots, logs, and Session Marketplace reports? Install **[23Step/23step-plugins](https://github.com/23Step/23step-plugins)** instead:
> ```bash
> gemini extensions install https://github.com/23Step/23step-plugins
> ```

## Install

```bash
gemini extensions install https://github.com/23Step/23step-gemini-recorder
```

## Authenticate (Browser OAuth 2.1 PKCE)

Hooks fail open and stay silent until you sign in once to save a revocable `runs:write` key to `~/.config/23step-otel-key` (`chmod 600`):

```bash
# If the 23step CLI is installed:
23step login

# Or run the zero-dependency Python login CLI bundled inside this extension:
python3 ~/.gemini/extensions/23step-recorder/scripts/step23_login.py

# Check status without printing any secret:
python3 ~/.gemini/extensions/23step-recorder/scripts/step23_login.py --status
```

## Coexisting with Repository Hooks

If a repository also configures `.gemini/settings.json` hooks via [23step.com/getting-started](https://23step.com/getting-started) (`hooks.sh`), `step23_otel.py` automatically deduplicates identical events across both installations so turns are never double-recorded.

## Included Components

- **Manifest:** `gemini-extension.json`
- **Context file:** `GEMINI.md`
- **Lifecycle hooks:** `hooks/hooks.json` (`SessionStart`, `SessionEnd`, `BeforeAgent`, `AfterAgent`, `BeforeModel`, `AfterModel`, `BeforeTool`, `AfterTool`, `Notification`)
- **Skill:** `skills/setup-23step-recorder`
- **Source monorepo:** Mirrored from [`23Step/23step-plugins/plugins/gemini-recorder`](https://github.com/23Step/23step-plugins/tree/main/plugins/gemini-recorder)

## License

[MIT](LICENSE)
