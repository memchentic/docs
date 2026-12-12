# Install Marketplace

The **Memchentic** plugin teaches your coding agent when to recall, when to
save, and how to use Memchentic well. Import it from
`https://github.com/memchentic/memchentic`.

Install the plugin and connect Memchentic. The agent then recalls and captures
on its own. You do not need to load a skill or run `/memchentic` to start that
habit.

The plugin does not replace the server. Connect Memchentic separately:
{doc}`connect-mcp`.

## Cursor

1. Dashboard → Settings → Plugins.
2. Import `https://github.com/memchentic/memchentic`.
3. Install **Memchentic**.

Or from a terminal:

```shell
agent plugin marketplace add https://github.com/memchentic/memchentic.git
```

Cursor injects the recall and capture loop through always-on plugin rules.

## Claude Code

```shell
claude plugin marketplace add memchentic/memchentic
claude plugin install memchentic@memchentic
```

Claude Code injects the same loop through the plugin session-start hook after
install. No manual skill load.

## OpenCode

OpenCode has no marketplace catalog format, so install the plugin package
from the git subdirectory (tested on OpenCode 2.5.1; the V1 twin targets
1.18.29 or newer on a best-effort basis):

```shell
opencode plugin add 'github:memchentic/memchentic#main::path:marketplace/plugins/memchentic'
```

or in `opencode.json(c)` (V2; on V1 the same entry under the `plugin` key):

```jsonc
{ "plugins": ["github:memchentic/memchentic#main::path:marketplace/plugins/memchentic"] }
```

OpenCode injects the same loop inside the session: the full text on the
first model request, a short reminder on later prompts, and mid-turn nudges
after long stretches without a recall or a save. The end-of-turn check is a
one-shot follow-up message, a best-effort approximation of the Claude Code
and Cursor stop hooks. Then connect Memchentic separately ({doc}`connect-mcp`)
— the plugin alone does nothing without it, and stays silent while no
Memchentic server is connected.

## GitHub Copilot CLI

```shell
copilot plugin marketplace add memchentic/memchentic
copilot plugin install memchentic@memchentic
```

Copilot CLI injects the loop through the plugin `sessionStart` hook after
install.

## OpenAI Codex

```shell
codex plugin marketplace add memchentic/memchentic
```

Codex injects the loop through the plugin `SessionStart` hook. One-time host
setup: enable `[features] hooks = true` and trust this plugin’s hook (via
`/hooks` or Settings → Hooks). After that, install is enough — no per-session
skill load.

## After install

1. Connect Memchentic ({doc}`connect-mcp`).
2. If the server is not connected, the plugin stays idle.
3. More about what the plugin teaches: {doc}`marketplace`.
   What the agent can do: {doc}`mcp-tools`.
