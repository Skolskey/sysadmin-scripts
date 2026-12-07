# sysadmin-scripts

Small Bash tools I use day to day for network and website diagnostics. They run on Linux and macOS.

## Install

```bash
git clone https://github.com/Skolskey/sysadmin-scripts.git ~/sysadmin-scripts
export PATH="$HOME/sysadmin-scripts:$PATH"   # add to ~/.bashrc or ~/.zshrc
```

Dependencies: `curl`, `ping`, `nc`, `mtr` (for `check_ping -M`), `jq` (optional, for `myip`).
On macOS, `coreutils` provides `gtimeout` / `gdate` (`brew install coreutils`).

## Tools

| Script | What it does |
|---|---|
| `check_ping` | Watches a host by ping or TCP port: live dashboard, down/up thresholds, log, voice alerts and a hook script run on every state change. `-M` runs `mtr` with a live progress table (100 packets by default, `-n` to change). See `check_ping -h`. |
| `check_abuse` | Checks whether a site on a given IP is real content or a parking/default page (content heuristics and scoring): `check_abuse [-v] domain ip`. Batch mode pulls every link out of arbitrary text and checks them in parallel (status, HTTP code, size, title): `pbpaste \| check_abuse` or `check_abuse -f text.txt`; `-n` only lists the links. Single URL: `check_abuse URL` (understands `hxxps://` and `[.]`). Only `REMOVED` (404/410) counts as gone. |
| `myip` | Shows your public IP with location, ASN and timezone (via ipinfo.io). |

`check_ping` and `check_abuse` use strict mode (`set -euo pipefail`), `getopts` argument parsing, input validation and `trap` cleanup.

## License

MIT
