# wssh

Run remote Wayland GUI applications over SSH using [waypipe](https://gitlab.freedesktop.org/mstoeckl/waypipe), with automatic [Teleport](https://goteleport.com/) support.

## The problem

`waypipe ssh` uses SSH Unix domain socket forwarding (`-R` with `StreamLocalForward`) to relay the Wayland protocol. Teleport's SSH nodes don't support Unix socket forwarding, so `waypipe ssh` fails:

```
Warning: remote port forwarding failed for listen path /tmp/waypipe-server-XXX.sock
```

## The solution

`wssh` bridges waypipe over TCP using `socat`, automatically detecting Teleport and choosing the right forwarding strategy:

- **Mode R** (plain SSH): Uses `ssh -R` to forward a TCP port back to the local machine. Simple, single SSH session.
- **Mode L** (Teleport): Uses `ssh -L` to forward a local TCP port to the remote machine. Works around Teleport's lack of `-R` support.

## Requirements

**Both machines:**
- [waypipe](https://gitlab.freedesktop.org/mstoeckl/waypipe) (0.8+)
- [socat](http://www.dest-unreach.org/socat/)

**Local machine:**
- A running Wayland compositor
- [tsh](https://goteleport.com/docs/connect-your-client/tsh/) (if using Teleport)

## Installation

```bash
cp wssh ~/bin/
chmod +x ~/bin/wssh
```

## Usage

```bash
wssh [options] <host> [command] [args...]
```

If no command is given, a login shell is started (like `ssh -X` style usage).

### Examples

```bash
# Launch a terminal
wssh myserver foot

# Launch a browser
wssh myserver qutebrowser

# Interactive shell session
wssh myserver

# Debug mode
wssh -d myserver foot

# Use lz4 compression
wssh -c lz4 myserver foot
```

### Options

| Flag | Description |
|------|-------------|
| `-c <method>` | Compression: `lz4`, `zstd`, `none` (default: `zstd`) |
| `-d` | Enable debug output from waypipe and socat |
| `-m <R\|L>` | Force forwarding mode (auto-detected if omitted) |

### Environment variables

| Variable | Description |
|----------|-------------|
| `WSSH_PORT` | TCP port for the bridge (default: `19876`) |
| `WSSH_COMPRESS` | Default compression method (default: `zstd`) |

## How it works

```
local                              remote
─────                              ──────
waypipe client                     waypipe server ← app
     ↕                                  ↕
unix socket                        unix socket
     ↕                                  ↕
   socat ──── TCP:PORT ──ssh── TCP:PORT ──── socat
```

`wssh` bridges waypipe's Unix sockets over TCP using `socat` on both ends, with SSH forwarding the TCP port between machines.

**Plain SSH** uses `ssh -R` (remote forward) in a single session. **Teleport** doesn't support `-R`, so `wssh` auto-detects it and uses `ssh -L` (local forward) with multiple sessions instead.

Teleport is detected by checking `ssh -G <host>` for `tsh` in the `ProxyCommand`. Override with `-m R` or `-m L`.

## Desktop integration

- **Qt applications**: `wssh` sets `QT_QPA_PLATFORM=wayland` automatically, so Qt apps like qutebrowser work without extra configuration.
- **Dark mode**: If your local desktop uses dark mode (detected via the freedesktop color-scheme portal), `wssh` forwards `GTK_THEME=Adwaita:dark` and `ADW_DEBUG_COLOR_SCHEME=prefer-dark` to remote GTK/libadwaita applications.

## Limitations

- Uses a fixed TCP port, so only one `wssh` session per host can run at a time (override with `WSSH_PORT`)
- Mode L requires three SSH sessions vs one for Mode R
- In login-shell mode (`wssh host` with no command), only one GUI app can run at a time — launching a second app after the first exits will fail. Use `wssh host <command>` for reliable single-app sessions.
- GPU buffer sharing (DMABUFs) may not work if the remote user lacks `/dev/dri/renderD128` permissions

## License

MIT
