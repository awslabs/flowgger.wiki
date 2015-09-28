[Cap'n Proto](https://capnproto.org/) is by far the fastest supported output format.

It can be selected in the `[output]` section of the configuration file:

```toml
[output]
format = "capnp"
```

Records are serialized using the [record.capnp file](https://github.com/jedisct1/flowgger/blob/master/record.capnp).