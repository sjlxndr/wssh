# wssh

Run remote Wayland GUI applications over SSH using [waypipe](https://gitlab.freedesktop.org/mstoeckl/waypipe), with automatic [Teleport](https://goteleport.com/) support.

## The problem

`waypipe ssh` uses SSH Unix domain socket forwarding (`-R` with `StreamLocalForward`) to relay the Wayland protocol. Teleport's SSH implementation doesn't support Unix socket forwarding or `-R`, so `waypipe ssh` fails:

```
Warning: remote port forwarding failed for listen path /tmp/waypipe-server-XXX.sock
```

## The solution

`wssh` bridges waypipe over TCP using `socat`, with SSH forwarding the TCP port between machines.

- **Mode R** (default): Uses `ssh -R` to forward a TCP port back to the local machine. Single SSH session, works with both plain SSH and Teleport (via `tsh proxy ssh` as a ProxyCommand).
- **Mode L** (legacy): Uses `tsh ssh -L` to forward a local TCP port to the remote machine. Multiple sessions, fallback only.

Teleport is auto-detected from the SSH config. When detected, `wssh` uses `tsh proxy ssh` as an OpenSSH ProxyCommand, giving full `-R` support in a single session — no need for Mode L's multi-session workaround.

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
wssh myserver google-chrome

# Interactive shell session
wssh myserver

# Set remote environment variables
wssh -e LIBVA_DRIVER_NAME=radeonsi myserver firefox

# Debug mode
wssh -d myserver foot

# Use lz4 compression
wssh -c lz4 myserver foot

# Force legacy Teleport mode
wssh -m L myserver foot
```

### Options

| Flag | Description |
|------|-------------|
| `-c <method>` | Compression: `lz4`, `zstd`, `none` (default: `zstd`) |
| `-d` | Enable debug output from waypipe and socat |
| `-e <VAR=val>` | Set remote environment variable (repeatable) |
| `-m <R\|L>` | Force forwarding mode: R (default) or L (legacy) |

### Environment variables

| Variable | Description |
|----------|-------------|
| `WSSH_PORT` | Base TCP port for the bridge (default: random in `19876-20875`) |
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

**Plain SSH** uses `ssh -R` (remote forward) in a single session. **Teleport** is detected by checking `ssh -G <host>` for `tsh` in the `ProxyCommand`. When found, `wssh` ensures the ProxyCommand uses `tsh proxy ssh` (upgrading if needed) so that standard OpenSSH `-R` forwarding works. Override with `-m R` or `-m L`.

## Desktop integration

- **Wayland environment**: `wssh` sets `QT_QPA_PLATFORM=wayland`, `GDK_BACKEND=wayland`, `XDG_SESSION_TYPE=wayland`, and `MOZ_ENABLE_WAYLAND=1` automatically.
- **Dark mode**: If your local desktop uses dark mode (detected via the freedesktop color-scheme portal), `wssh` forwards `GTK_THEME=Adwaita:dark` and `ADW_DEBUG_COLOR_SCHEME=prefer-dark` to remote GTK/libadwaita applications.
- **Custom environment**: Use `-e VAR=val` (repeatable) to set additional remote environment variables.

## Limitations

- Stale TCP ports from crashed sessions may take time to release on Teleport hosts
- Mode L requires multiple SSH sessions vs one for Mode R
- In login-shell mode (`wssh host` with no command), only one GUI app can run at a time — launching a second app after the first exits will fail. Use `wssh host <command>` for reliable single-app sessions.
- GPU buffer sharing (DMABUFs) may not work if the remote user lacks `/dev/dri/renderD128` permissions
- Snap-confined applications (e.g. snap chromium) may not be able to access waypipe's Wayland socket due to AppArmor restrictions — use non-snap packages instead

## License

MIT
