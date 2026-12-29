# ios-sim

`xcrun simctl`, wrapped: list the simulator devices and runtimes this Mac has.

```sh
ship-proven plugin add github.com/mikelear/leartech-plugins/ios-sim
ship-proven plugin try ios-sim
```

Health is `xcrun simctl help`. An empty runtime list means no simulator can boot — install a runtime from Xcode > Settings > Platforms.

`plugin try ios-sim` calls `list_runtimes` and expects `iOS` in the output.
