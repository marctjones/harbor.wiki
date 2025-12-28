# Harbor Architecture

Harbor is a local desktop app framework that embeds the Servo browser engine.

## High-Level Design

```
Your Web App (Flask/etc) ←→ Unix Socket ←→ Harbor (Servo rendering) ←→ User
```

## Component Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                          HARBOR                                  │
│  - app.toml configuration                                        │
│  - BackendManager (gunicorn, Flask, etc.)                        │
│  - UdsConnector (blocks TCP)                                     │
│  - External link → OS browser                                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      RIGGING                                     │
│  - WebView API                                                   │
│  - Window management (winit/surfman)                             │
│  - Servo embedding                                               │
│  - Pluggable Connector trait                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVO (upstream)                            │
│  - WebRender (GPU rendering)                                     │
│  - Stylo (CSS engine)                                           │
│  - Layout                                                        │
│  - Script (JavaScript via SpiderMonkey)                          │
└─────────────────────────────────────────────────────────────────┘
```

## Key Concepts

### UDS-Only Networking

Harbor cannot access the internet. All networking goes through Unix Domain Sockets to local backends. This is enforced by the `UdsConnector` which blocks TCP URLs.

### Backend Lifecycle

1. Harbor reads `app.toml` configuration
2. Starts backend process (gunicorn, Flask, etc.)
3. Waits for socket to be ready
4. Launches WebView pointing to socket URL
5. Monitors backend health
6. Restarts on crash if configured
7. Stops backend on application exit

### External Links

When users click links to external URLs (not `http::unix:`):
- Harbor does NOT navigate to them (can't - no TCP)
- Opens them in the OS default browser (`xdg-open`, `open`, `start`)

## Why This Design?

1. **Security**: No network exposure - backend only accessible via IPC
2. **Performance**: Lower latency than TCP loopback
3. **Simplicity**: Use familiar web technologies for desktop apps
4. **Control**: Full control over the rendering pipeline via Servo
