# opendal-layer-async-backtrace

[![CI](https://github.com/opendal-contrib/opendal-layer-async-backtrace/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-layer-async-backtrace/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/opendal-layer-async-backtrace.svg)](https://crates.io/crates/opendal-layer-async-backtrace)
[![docs.rs](https://docs.rs/opendal-layer-async-backtrace/badge.svg)](https://docs.rs/opendal-layer-async-backtrace)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/LICENSE)

> **Note:** This project is independently developed and released, and
> community-maintained outside the Apache Software Foundation (ASF). It is
> derived from Apache OpenDAL™ (<https://github.com/apache/opendal>).
>
> The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project.
>
> Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-layer-async-backtrace` records logical stack traces with `async-backtrace`
for service and reader operations, HTTP request dispatch, and tasks submitted
through the OpenDAL executor. When a service or reader operation waits on a
response body, inspect the frame for that operation.

## Compatibility

| `opendal-layer-async-backtrace` | `opendal-core` |
| :--- | :--- |
| `0.60.0` | `0.60.0` |

## Use with `opendal-core`

Add the split crates directly:

```shell
cargo add opendal-core opendal-layer-async-backtrace
```

Pass a configured layer to `Operator::layer`:

```rust
use opendal_core::Operator;
use opendal_layer_async_backtrace::AsyncBacktraceLayer;

fn add_layer(operator: Operator, layer: AsyncBacktraceLayer) -> Operator {
    operator.layer(layer)
}
```

Construct and configure `layer` as described in the API documentation before
composing it with an operator.

## Documentation

- [Rust API documentation](https://docs.rs/opendal-layer-async-backtrace)
- [Apache OpenDAL production guide](https://opendal.apache.org/docs/core/production/)
- [Apache OpenDAL documentation](https://opendal.apache.org/docs/)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/NOTICE).
