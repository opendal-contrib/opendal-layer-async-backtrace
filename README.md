# Apache OpenDAL™ Async Backtrace Layer

[![CI](https://github.com/opendal-contrib/opendal-layer-async-backtrace/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-layer-async-backtrace/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/LICENSE)

> **Note:** This project is maintained by the Apache OpenDAL™ PMC as a community-supported out-of-tree component under `opendal-contrib`. It is developed and released independently outside the Apache Software Foundation (ASF) release process. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-layer-async-backtrace` records logical stack traces with `async-backtrace`
for service and reader operations, HTTP request dispatch, and tasks submitted
through the OpenDAL executor. When a service or reader operation waits on a
response body, inspect the frame for that operation.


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
- [Apache OpenDAL production guide](https://opendal.apache.org/docs/core/production)
- [Apache OpenDAL documentation](https://opendal.apache.org/docs/)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-layer-async-backtrace/blob/main/NOTICE).
