# leartech-plugins

Local-tool plugin manifests for the ship-proven shell — the `plugin__<name>__<tool>`
lane. A plugin here is ONE JSON file under `plugins/`, describing a capability that
already exists on the operator's machine (a headless browser, a simulator, a CLI) as
tools the model may call.

Nothing in the shell knows this repository exists. Installing from it is naming it:

```sh
ship-proven plugin add github.com/mikelear/leartech-plugins/render
ship-proven plugin add github.com/mikelear/leartech-plugins/ios-sim
```

which fetches `plugins/<name>.json` from `raw.githubusercontent.com` at `main`,
health-checks it against THIS machine, and records it in `~/.config/leartech/plugins.json`
with the URL as its `source`.

## A manifest

| field | what it does |
|---|---|
| `name` | the middle of `plugin__<name>__<tool>`; no `__` |
| `requires` / `requiresAnyOf` | binaries that must resolve (any-of for a capability with many names) |
| `resolveAs` | the placeholder the resolved any-of binary binds to (`{bin}` by default) |
| `health` | an argv that must exit 0 — run at install AND at every shell startup |
| `tools[]` | `name`, `description`, `schema`, `effect` (`reads` / `executes`), `command` (an argv template with `{arg}` placeholders) |

`effect: executes` tools ride the shell's `--allow-exec` approval gate exactly like
`local__bash`. A plugin unhealthy at startup is skipped and named, never silently absent.

## Plugins here

| name | what it wraps | needs |
|---|---|---|
| `render` | headless Chrome: HTML → PNG at a phone viewport | Chrome/Chromium anywhere the any-of list finds it |
| `ios-sim` | `xcrun simctl` — list devices and runtimes | Xcode command-line tools |

## Try it

Each manifest can carry an `example` (a tool, its args, and a substring the output must contain) and `install` hints per dependency. `ship-proven plugin try <name>` runs the example through the same command path the model's tool call uses — and when the dependency is missing it prints the install hint instead.

```sh
ship-proven plugin try ios-sim
ship-proven plugin try render
```

## run

`run: {tool, description}` names the ONE tool that does what the plugin is for (ios-sim: `launch`; render: `screenshot`). The shell marks it in the model's tool description (`[plugin:ios-sim · run]`), in `/plugins`' RUN column, in the startup banner and at the end of `plugin try`; `example` stays the side-effect-free check.
