# Harbor Wiki

Welcome to the Harbor wiki - documentation for the local desktop app framework.

## Overview

Harbor is an **Electron alternative** built in Rust that embeds the Servo rendering engine. It connects web frontends to local backends over Unix Domain Sockets (not TCP networking).

## Current Status (January 2026)

**Rigging Dependency (Phase 1): ✅ COMPLETE**
- All Servo patches apply cleanly
- ServoBuilder::with_connector() API ready
- Ready for Harbor integration

**Rigging Dependency (Phase 2): 🚧 IN PROGRESS**
- Servoshell embedding code being integrated
- Harbor blocked until Phase 2 complete

**Harbor Status:**
- Phase 1 (backend management): ✅ Complete
- Phase 5 (Servo integration): ⏸️ Blocked (waiting on Rigging Phase 2)

See [IMPLEMENTATION_PLAN.md](https://github.com/marctjones/harbor/blob/main/IMPLEMENTATION_PLAN.md)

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
