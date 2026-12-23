[![License](https://img.shields.io/badge/license-MIT-blue.svg)](http://choosealicense.com/licenses/mit/)

# vscp-admin

A browser-based administration interface for a VSCP server.

It is a set of static HTML pages that talk to the VSCP daemon over its
websocket interface. Open the pages from the daemon's web server, or from any
web server that can reach the daemon.

## Pages

| Page | What it is for |
|---|---|
| `index.html` | Start page and main menu |
| `client.html` | A client window: send and receive VSCP events |
| `dm.html` | The daemon's decision matrix |
| `variable.html` | Maintain remote variables |
| `users.html` | Maintain users |
| `logview.html` | View the logs |
| `conntest.html` | Test the connection to the server |

## Setup

Set the connection details in `js/settings.js`:

- `url`: the websocket address of the server, for example `ws://localhost:8884/ws1`.
  Use `wss://` for a server with TLS.
- `user`, `password` and `authdomain`: the account to log in with.
- `vscpkey`: the 32-byte key (64 hex characters) set in the security settings
  of the VSCP server. Keep it secret.

The values in the file are examples. Change them before you use the pages on
a network.

## Status

The interface (version 1.8) was last updated in 2019, for the VSCP daemon of
that time. Check that your server still offers the websocket interface it
uses before you set it up.

## Documentation

- The VSCP specification and documentation: <https://docs.vscp.org>
- The VSCP project: <https://www.vscp.org>

## Changes

See [README_CHANGES.md](README_CHANGES.md).

## Licence

MIT. See [LICENSE](LICENSE). Libraries under `js/` and `lib/` keep their own
licences.

---
Copyright © 2000-2026 Åke Hedman, Grodans Paradis AB
