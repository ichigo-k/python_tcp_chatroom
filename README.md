# Python TCP Chatroom

A multi-user terminal chatroom built on raw TCP sockets and threads, using only Python's standard library. It has an admin account that can kick and permanently ban users.

## Features

- Many clients at once, each handled on its own thread.
- Nickname handshake on join, plus broadcast join and leave notices.
- **Admin commands.** Log in with the nickname `admin`, which asks for a password:
  - `/kick <name>` disconnects a user
  - `/ban <name>` disconnects a user and adds them to `bans.txt`, so they can't rejoin
- Non-admins who try admin commands get `[UNAUTHORIZED]`.

## How it works

```
client                     server
  │ ── connect ────────────▶ │
  │ ◀──────────── NICK ───── │
  │ ── nickname ───────────▶ │  check bans.txt
  │ ◀──────────── PASS ───── │  (admin only)
  │ ── password ───────────▶ │
  │ ◀── "Welcome <name>" ─── │  broadcast "<name> joined"
  │ ⇄ messages broadcast to all clients
```

## Running it

Start the server:

```bash
python3 server.py
```

Then open one or more terminals and run:

```bash
python3 client.py
```

The server binds to your machine's LAN IP on port `50505`, so clients on the same network can join.

> The admin password is hardcoded in `server.py` for demo purposes. Change it before running this anywhere real.

## Tech

Python 3 · `socket` · `threading`
