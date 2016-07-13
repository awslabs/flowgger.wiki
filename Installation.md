The current code is written for rust-nightly (1.12.0), but also works on rust-beta (1.11.0).
Both can be downloaded on the [Rust](https://www.rust-lang.org/) web site, or installed using [Multirust](https://github.com/brson/multirust) or [rustup](https://github.com/rust-lang-nursery/rustup.rs).

In addition to rust-nightly, the openssl-dev system package (or LibreSSL) is required for TLS support, as well as the Snappy library (`libsnappy-dev`) for Kafka support.

The source code can be downloaded from the [Flowgger repository](https://github.com/jedisct1/flowgger).

After having installed rust-nightly, compile with the usual:

    cargo build --release

And copy the `target/release/flowgger` file anywhere; this is the only file you need.

Flowgger also includes optional support for TLS-ECDHE, which requires a modern version of LibreSSL or OpenSSL (>= 1.2.0).

This has to be enabled using a "feature":

    cargo build --release features="ecdh"

It also includes optional support for using coroutines instead of dedicating a thread to each client. This requires rust-nightly and pulls additional dependencies. It can be enabled with the "coroutines" feature:

    cargo build --release features="coroutines"

Support for Kafka is compiled in by default, but is optional. If Kafka is not required, it can be disabled with the `without_kafka` feature in order to remove the `libsnappy` dependency and reduce the executable size.

Features can be combined"

    cargo build --release features="ecdh coroutines"

Docker images
-------------

Pre-built [Flowgger Docker images](https://hub.docker.com/r/jedisct1/flowgger/) are available on the Docker Hub.

In these images, Flowgger is linked against LibreSSL and includes all optional features.