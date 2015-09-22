Messages can be directly read from the standard input.

```toml
[input]
type = "stdin"
```

Optional properties:

* `framing="<splitter>"` (defaults to `line`): indicates how messages are [[split|Splitters]].
