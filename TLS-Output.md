Flowgger's output stream can be sent over to other Flowgger instances or to any logging service accepting one of its output formats over a TLS connection, such as Graylog.

In order to use the TLS output, the `[output]` section of the configuration file has to set the `type` and `connect` properties:

```toml
[output]
type = "tls"
connect = [ "172.16.205.127:6514", "172.16.205.128:6514"  ]
```

`connect` must be a list of one or more `IP:port` tuples.

Flowgger will establish as many connections as the selected number of threads, keep these connections open and automatically reconnect as needed, and spread the load across available servers.

