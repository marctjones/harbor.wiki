# Harbor Wiki

Welcome to the Harbor wiki - documentation for the local desktop app framework.

## Overview

Harbor is an **Electron alternative** built in Rust that embeds the Servo rendering engine. It connects web frontends to local backends over Unix Domain Sockets (not TCP networking).

## Quick Links

- [[Architecture]] - How Harbor works
- [[Transport-URLs]] - The `http::unix:` URL format
- [[Backend-Configuration]] - Configuring gunicorn, Flask, etc.

## Related Projects

- [Rigging](https://github.com/marctjones/rigging) - Servo embedding library
- [Compass](https://github.com/marctjones/compass) - Privacy browser (uses Rigging)
- [Servo](https://github.com/servo/servo) - The browser engine

## Getting Started

```bash
# Clone and build
git clone https://github.com/marctjones/harbor.git
cd harbor
cargo build

# Run the example
cargo run -- --example hello-flask
```

## Issue Tracker

See [GitHub Issues](https://github.com/marctjones/harbor/issues) for bugs and features.
