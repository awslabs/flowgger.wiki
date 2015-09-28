The `debug` output type simply prints each record onto the standard output.

This is especially useful for debugging purposes.

It can be enabled in the `output` section:

```toml
[output]
type = "debug"
```

Optional properties:

* `debug_lf = true|false`: if set to `false`, do not insert line feeds between messages.