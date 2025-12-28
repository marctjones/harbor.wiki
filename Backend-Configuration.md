# Backend Configuration

Harbor manages backend processes via `app.toml` configuration.

## Configuration Structure

```toml
[app]
name = "My App"
version = "1.0.0"

[backend]
command = "gunicorn"
args = ["--bind", "unix:/tmp/app.sock", "-w", "4", "app:app"]
socket = "/tmp/app.sock"
workdir = "/path/to/app"
startup_timeout = 30
restart_on_crash = true

[backend.env]
FLASK_ENV = "development"

[frontend]
url = "http::unix///tmp/app.sock/"
width = 1200
height = 800
title = "My Application"

[settings]
devtools = false
log_level = "info"
```

## Backend Examples

### Flask with Gunicorn

```toml
[backend]
command = "gunicorn"
args = ["--bind", "unix:/tmp/app.sock", "-w", "4", "app:app"]
socket = "/tmp/app.sock"

[backend.env]
FLASK_APP = "app.py"
```

### uWSGI

```toml
[backend]
command = "uwsgi"
args = ["--socket", "/tmp/app.sock", "--wsgi-file", "app.py", "--callable", "app"]
socket = "/tmp/app.sock"
```

### FastAPI with Uvicorn

```toml
[backend]
command = "uvicorn"
args = ["main:app", "--uds", "/tmp/app.sock"]
socket = "/tmp/app.sock"
```

### Node.js with Express

```toml
[backend]
command = "node"
args = ["server.js"]
socket = "/tmp/app.sock"

[backend.env]
SOCKET_PATH = "/tmp/app.sock"
```

### Flask Development Server

```toml
[backend]
command = "flask"
args = ["run", "--host=unix:/tmp/app.sock"]
socket = "/tmp/app.sock"

[backend.env]
FLASK_APP = "app.py"
FLASK_ENV = "development"
```

## Configuration Options

### Backend Section

| Field | Type | Description |
|-------|------|-------------|
| `command` | String | Executable to run |
| `args` | Array | Command-line arguments |
| `socket` | String | Path to Unix socket |
| `workdir` | String | Working directory |
| `startup_timeout` | Integer | Seconds to wait for socket |
| `restart_on_crash` | Boolean | Auto-restart on failure |
| `env` | Table | Environment variables |

### Frontend Section

| Field | Type | Description |
|-------|------|-------------|
| `url` | String | Transport-aware URL |
| `width` | Integer | Window width in pixels |
| `height` | Integer | Window height in pixels |
| `title` | String | Window title |
| `resizable` | Boolean | Allow resize |
| `fullscreen` | Boolean | Start fullscreen |

## Socket Lifecycle

1. Harbor cleans up any existing socket file
2. Starts the backend command
3. Polls for socket creation
4. Verifies socket is connectable
5. Reports error if timeout exceeded

## See Also

- [[Transport-URLs]]
- [[Architecture]]
