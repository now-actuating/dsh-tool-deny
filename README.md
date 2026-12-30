# dsh-tool-deny

<div align="center">

<p>
<strong>English</strong> · <a href="README.zh.md">简体中文</a>
</p>

<p>
<a href="https://www.npmjs.com/package/dsh-tool-deny"><img alt="npm version" src="https://img.shields.io/npm/v/dsh-tool-deny?color=5b8def&label=npm"></a>
<a href="https://github.com/hhuangpanda/dsh-tool-deny/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/hhuangpanda/dsh-tool-deny/actions/workflows/ci.yml/badge.svg"></a>
<a href="https://awesome-dsh-plugin.com/p/hhuangpanda/dsh-tool-deny/"><img alt="Awesome DSH Plugin" src="https://awesome-dsh-plugin.com/badge.svg"></a>
</p>

<img alt="dsh-tool-deny" src="assets/splash.png" width="800">

</div>

Choose which tools each agent preset gets in [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (dsh).

A plugin loaded at the root of a profile registers its tools globally, so every preset inherits them. A preset can add plugins, but it has no setting to remove a global tool. dsh-tool-deny fills that gap with a few lines of YAML.

## Fork modifications

- **Feature change**: Adds a "Built-in tools by preset" table on the plugin page (client UI, locales and icon, plus the `lib/management.js` RPC routes) so users can hide DSH built-in tools per preset without YAML; it edits only `hideByPreset` of this bundle's own root row.
- **Feature change**: Inserts that root row `dsh-tool-deny` with an empty config in `cordis.patch.yml`, giving the table a row to edit while hiding nothing by default.
- **Feature change**: Hiding a tool (through the table, `hideByPreset`, or preset-local `hide`) also blanks its `tool:<name>` system prompt section for the same agents, so hidden tools' instructions are not sent; duplicate section names are applied once.
- **Feature change**: `engines.dsh` declares only the DSH lines this fork was checked on (`>=0.2.1-rc.1 <0.3.0-0 || >=0.4.1-alpha.1 <0.5.0-0`) instead of upstream's `<1.0.0-0`, so unchecked releases such as 0.3.x are refused rather than run.
- **Feature change**: `package.json` sets `"private": true` and drops `publishConfig`, because the fork is installed from GitHub commits and must never be published to npm under the upstream name.
- **Problem fix**: The table reads each scope's tools through `listTools`, which calls the DSH tool registry's `getAll(scope)` and falls back to `definitions(scope)`, because DSH 0.2.3 replaced `definitions()` with `getAll()` and the table's `state` and `setHidden` requests failed from 0.2.3 on.

## Features

| Option | Where | Value | What it does |
|---|---|---|---|
| `hideByPreset` | Root row | Map of preset id to tool names | Removes tools from the model's tool list for the presets you name |
| `hide` | Inside a preset | Tool names | Same, for the preset that mounts the plugin |
| `deny` | Inside a preset | Tool names | Keeps tools listed, but refuses every call |
| `hideSections` | Either | Section names | Blanks global system prompt sections for those agents |

Use `hideByPreset` in a root row, and `hide` and `deny` in a preset row. If a row sets `hideByPreset`, `hide` and `deny` are ignored and a warning is logged.

Hidden tools cost no tokens, because their definitions are never sent to the model. Other presets are unaffected. Subagents, automation runs and resumed sessions are covered too.

## Fork: built-in tools by preset table

This fork (`now-actuating/dsh-tool-deny`, `0.1.3+mod.1`) adds a table to the plugin's page in **Plugins**: open **Tool deny** and use **Built-in tools by preset**.

- Columns are the profile's agent presets; rows are the tools DSH ships (`@deepseek-ai/*` packages), each shown with its package.
- A green dot with a soft halo means the preset sees the tool, red means it is hidden, and `–` means the preset does not have that tool.
- Clicking a dot asks for confirmation, then edits only `hideByPreset` of the bundle's own `dsh-tool-deny` row through the DSH config editor. The plugin restarts and re-applies the lists to running agents too.
- The bundle patch now inserts that root row with an empty config, so nothing is hidden until you change the table.
- A tool's package is read from where its `execute` function was defined (Node inspector, in-process). Third-party and MCP tools are not listed; you can still hide them in YAML.

## Requirements

| Plugin version | Supported dsh versions |
| --- | --- |
| 0.1.3 and later | 0.2.1-rc.1 to the latest 0.x release (this fork's `0.1.3+mod.1`: 0.2.1-rc.1 to the latest 0.2 release, and 0.4.1-alpha.1 to the latest 0.4 release) |
| 0.1.2 | 0.2.1-rc.1 to the latest 0.2 release |
| 0.1.1 and earlier | 0.2.1-rc.1 to 0.2.2-rc.1 (`hideByPreset` does nothing on 0.2.2-rc.2 and later) |

## Install

```sh
dsh plugin --profile web add dsh-tool-deny
```

The plugin does nothing until you configure it.

## Quick start

Say you installed a plugin that adds `image_search` and `translate`, and you want to keep them away from your `minimal` and `reviewer` presets. Add this to your profile's `cordis.patch.yml`:

```yaml
- insert:
    - id: tool-deny-root
      name: dsh-tool-deny
      config:
        hideByPreset:
          minimal:
            - image_search
            - translate
          reviewer:
            - translate
```

Restart dsh. New `minimal` sessions no longer see either tool, `reviewer` sessions no longer see `translate`, and every other preset keeps both.

If several presets share a list, a YAML anchor avoids repeating it:

```yaml
hideByPreset:
  minimal: &extra-tools
    - image_search
    - translate
  reviewer: *extra-tools
```

## Use inside a preset

Use this when a preset should carry its own rules, or when you need `deny`. Add the row to the preset's `plugins` list:

```yaml
- id: tool-deny
  name: dsh-tool-deny
  config:
    hide:
      - image_search
    deny:
      - delete_records
```

`image_search` disappears from the list. `delete_records` stays listed, and calling it returns `"delete_records" is not available to this agent.`

## Hide or refuse?

Prefer hiding: the model never sees the tool, and you save its tokens. Use `deny` for tools that hiding can't reach, which are the ones a plugin registers on each agent directly (through `agent.ctx`) instead of globally. If you try to hide one, it stays visible.

## Hide prompt sections

Hiding a tool through the table, `hideByPreset`, or preset-local `hide` automatically blanks its global `tool:<name>` system prompt section for the same agents (for example, `workflow` also hides `tool:workflow`). Showing it again restores the original section. No extra configuration is needed; tools without such a section add no prompt text. Other presets are unaffected, including when existing agents reload their policy or switch presets. `deny` does not hide instructions.

For sections using other names, keep using `hideSections` alongside automatic hiding. Duplicate names are applied only once. A section explicitly listed in `hideSections` stays hidden while that explicit rule applies, even if its tool is shown again:

Some plugins add a global section to the system prompt. Blank it by name for the same agents:

```yaml
config:
  hideByPreset:
    minimal:
      - image_search
  hideSections:
    - my-plugin:notes
```

At the root, `hideSections` applies to every preset named in `hideByPreset`. The section name is defined by the plugin that registers it.

## Limitations

- **Failures are quiet.** If you remove the row or the plugin stops loading, the tools come back with no error. Don't rely on it as your only safeguard for a sensitive agent.
- **Lists are by name.** A new tool added by a plugin update stays visible until you add it.
- **Unknown names are skipped.** A tool name in `hide` or `hideByPreset` that doesn't exist logs a warning and is otherwise ignored. A misspelled `deny` name gets no warning and simply never matches, so check your spelling.
- **It hides tools, not plugins.** The plugin keeps running. Anything it does beyond its tools, such as acting as the provider behind `web_search`, is unchanged.
- **Preset switches can drop tools.** Switching a new session to another preset and back can leave out `subagent`, which is dsh behavior. Starting a fresh session restores it.

## How it works

In root mode, the plugin listens for `agent/created` and `agent-preset/selected`, looks up the agent's preset, and calls `ctx.tools.restrict({ deny })` on that agent. dsh then filters those tools whenever it builds the agent's tool list. The tools stay registered, so other agents are unaffected. `deny` uses `ctx.tools.guard`, which rejects the call at execution time.

## License

[MIT](LICENSE)
