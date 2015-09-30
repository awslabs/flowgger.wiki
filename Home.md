Flowgger is a fast, simple and lightweight data collector written in Rust.

It reads log entries over a given protocol, extracts them, decodes them using a given
format, re-encodes them into a different format, and asynchronously pushes the
result into a remote data store.

Flowgger is designed to be:
- Paranoid: it carefully validates input data to prevent injection of malformed/incomplete records down the chain.
- Safe: written in Rust, without any `unsafe` code.
- Fast: even though messages are systematically parsed and validated, Flowgger is orders of magnitude faster than Logstash and Fluentd.
- Standalone: it comes as a single executable file, and doesn't require a JVM.

Flowgger supports common [[input types|Input Types]]: [[stdin|Stdin Input]], [[UDP|Udp Input]], [[TCP|Tcp Input]], [[TLS|Tls Input]] and [[Redis|Redis Input]], as well as multiple [[input formats|Decoders]]: [[JSON (GELF)|GELF Decoder]], [[LTSV|LTSV Decoder]], [[Cap'n Proto|Cap'n Proto Decoder]] and [[RFC5424|RFC5424 Decoder]].
Normalized messages can be sent to Kafka, Graylog, to downstream Flowgger servers, or load balanced to other log collectors for further processing.

# Table of contents
- [[Installation|Installation]]
- [[Configuration|Configuration]]
- [[Input types|Input Types]]
- [[Message splitters|Splitters]]
- [[Decoders|Decoders]]
- [[Buffering|Buffering]]
- [[Encoders|Encoders]]
- [[Mergers|Mergers]]
- [[Output types|Output Types]]