# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`wssh` is a single Bash script (`wssh`) that runs remote Wayland GUI applications over SSH using waypipe, with automatic Teleport (tsh) support. It bridges waypipe's Unix sockets over TCP using socat, with SSH forwarding the TCP port between machines.

## Architecture

The script has two forwarding modes:

- **Mode R** (default): Uses `ssh -R` (remote forward) in a single SSH session. For Teleport hosts, it auto-upgrades the ProxyCommand to `tsh proxy ssh` so standard OpenSSH `-R` works.
- **Mode L** (legacy): Uses `tsh ssh -L` (local forward) with multiple separate SSH sessions. Fallback only.

Teleport is detected by checking `ssh -G <host>` output for `tsh` in the ProxyCommand. If the ProxyCommand isn't already `tsh proxy ssh`, wssh overrides it to ensure full OpenSSH compatibility (including `-R` forwarding).

Key flow: `waypipe client <-> unix socket <-> socat <-> TCP:PORT <-> ssh forward <-> TCP:PORT <-> socat <-> unix socket <-> waypipe server <-> app`

The remote socat uses `fork` to handle multiple connections — required for multi-process apps like browsers.

## Testing

No automated tests. Manual testing only:

```bash
# Basic smoke test with plain SSH
./wssh <host> foot

# Debug mode (verbose waypipe + socat output)
./wssh -d <host> foot

# Force mode L (Teleport legacy path)
./wssh -m L <host> foot

# Login shell mode (no command)
./wssh <host>

# Browser test (multi-process, needs fork on remote socat)
./wssh <host> google-chrome

# Custom env vars
./wssh -e LIBVA_DRIVER_NAME=radeonsi <host> firefox
```

## Shell conventions

- `set -e` is used; failures exit immediately
- Remote commands are passed as inline shell strings to SSH (not scripts)
- `rssh()` is a helper function that abstracts SSH vs tsh execution for Mode R vs Mode L
- `SSH_PROXY` bash array holds ProxyCommand options for Teleport (empty for plain SSH)
- Cleanup uses `kill 0` (kills entire process group) plus socket removal via trap
- Port is randomized (`19876 + RANDOM % 1000`) to avoid collisions with stale sessions
