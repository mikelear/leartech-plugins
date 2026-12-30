# ios-sim

`xcrun simctl`, wrapped: list the simulator devices and runtimes this Mac has.

```sh
ship-proven plugin add github.com/mikelear/leartech-plugins/ios-sim
ship-proven plugin try ios-sim
```

Health is `xcrun simctl help`. An empty runtime list means no simulator can boot — install a runtime from Xcode > Settings > Platforms.

`plugin try ios-sim` calls `list_runtimes` and expects `iOS` in the output.

## The rest of the tools

| tool | what it runs |
|---|---|
| `list_devices` | `xcrun simctl list devices available` |
| `list_runtimes` | `xcrun simctl list runtimes` |
| `boot` | `xcrun simctl boot <device>` |
| `install` | `xcrun simctl install <device> <app>` |
| `launch` | `xcrun simctl launch <device> <bundle>` |
| `screenshot` | `xcrun simctl io <device> screenshot <out>` |

The `device` is a UDID from `list_devices`; `plugin__ios-sim__boot` etc. are
`executes` tools, so they ask once like `local__bash`.

## run

`run` names the entry point: `plugin__ios-sim__launch` (launch an installed app
on a booted device). The model sees the tool as
`[plugin:ios-sim · run] …`, `/plugins` shows it in the RUN column, and
`/plugins try ios-sim` ends with `run it: plugin__ios-sim__launch`.
