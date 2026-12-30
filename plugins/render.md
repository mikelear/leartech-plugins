# render

Headless Chrome, declared so the model can SEE an HTML design option instead of describing it.

```sh
ship-proven plugin add github.com/mikelear/leartech-plugins/render
ship-proven plugin try render
```

Needs one of the Chrome/Chromium binaries in `requiresAnyOf`; `resolveAs: "bin"` binds the resolved path into the command, so it runs the browser the health check accepted.

`plugin try render` renders a data-URL page to `/tmp/plugin-try-render.png` and expects `bytes written to file` in the output.

## run

`run` is `plugin__render__screenshot` — the one tool that does what the plugin
is for.
