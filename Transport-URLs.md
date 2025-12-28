# Transport-Aware URLs

Harbor uses Rigging's transport-aware URL format to specify Unix socket connections.

## URL Format

```
scheme::transport//authority/path
```

## Examples

### Unix Domain Sockets

```
http::unix///tmp/app.sock/           # Absolute path (3 slashes)
http::unix//relative.sock/path       # Relative path (2 slashes)
https::unix///tmp/secure.sock/api/   # HTTPS over Unix socket
```

### Windows Named Pipes

```
http::pipe//myapp/                   # Named pipe
http::pipe//myapp/api/v1/users       # With path
```

## Comparison with Standard URLs

| Standard URL | Transport URL |
|--------------|---------------|
| `http://localhost:8000/` | `http::unix///tmp/app.sock/` |
| `http://localhost/api/` | `http::unix///tmp/app.sock/api/` |

## Why Transport-Aware URLs?

Standard URLs don't have a way to encode transport information. The `http://` scheme implies TCP, but we need Unix sockets.

The `scheme::transport//` format extends URL syntax without breaking parsers:
- Standard parsers see `http::unix` as the scheme (unusual but valid)
- Rigging's parser understands the transport portion

## In app.toml Configuration

```toml
[frontend]
url = "http::unix///tmp/myapp.sock/"
```

## See Also

- [Rigging Transport Layer](https://github.com/marctjones/rigging)
- [[Backend-Configuration]]
