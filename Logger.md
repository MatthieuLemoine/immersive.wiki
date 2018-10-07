**Immersive** provides a convenient logger to each command.

This logger supports the following log levels:
- `error`: log prefixed with red error label
- `warn`: log prefixed with yellow warn label
- `info`: log prefixed with green info label
- `debug`: log prefixed with blue debug label
- `log`: log without formatting


## Table

The logger also provides `table` method to display tabular data.

```javascript
logger.table({ rows, name: 'Table name' })
```
