# sysadmin-scripts

Small Bash tools I use day to day for network, DNS, mail and website diagnostics, plus a resumable rsync migration script. They run on Linux and macOS.

## Install

```bash
git clone https://github.com/Skolskey/sysadmin-scripts.git ~/sysadmin-scripts
export PATH="$HOME/sysadmin-scripts:$PATH"   # add to ~/.bashrc or ~/.zshrc
```

Dependencies: `curl`, `dig`, `ping`, `nc`, `telnet`, `rsync`, `ssh`, `mtr` (for `check_ping -M`), `jq` (optional, for `myip`).
On macOS, `coreutils` provides `gtimeout` / `gdate` (`brew install coreutils`).

## Tools

| Script | What it does |
|---|---|
| `check_ping` | Watches a host by ping or TCP port: live dashboard, down/up thresholds, log, voice alerts and a hook script run on every state change. `-M` runs `mtr` with a live progress table (100 packets by default, `-n` to change). See `check_ping -h`. |
| `check_abuse` | Checks whether a site on a given IP is real content or a parking/default page (content heuristics and scoring): `check_abuse [-v] domain ip`. Batch mode pulls every link out of arbitrary text and checks them in parallel (status, HTTP code, size, title): `pbpaste \| check_abuse` or `check_abuse -f text.txt`; `-n` only lists the links. Single URL: `check_abuse URL` (understands `hxxps://` and `[.]`). Only `REMOVED` (404/410) counts as gone. |
| `check_dns` | Shows a domain's delegation and resolves it through about 20 public DNS resolvers (Cloudflare, Google, Quad9, OpenDNS, AdGuard and others), grouped by filtering policy. Handy after DNS changes and for spotting resolvers that block a domain. |
| `site_response` | Breaks down a site's response time with curl: DNS lookup, connect, TLS, time to first byte, total. Can pin the request to a given IP (`--resolve`) to test a server before switching DNS. |
| `ptr` | PTR record for an IP, forward check of the PTR name, Spamhaus DBL lookup and the SMTP banner on port 25. Quick mail-server sanity check. |
| `rsync_migrate` | Migrates large directory trees (CDN or site content) from a source server with rsync: parallel per-directory jobs, two passes (bulk copy, then a final sync), copy windows by hour of day, bandwidth limit, `--dry-run` to test connections and estimate sizes, a `status` dashboard and optional notifications. Runs on the target server; set the source host, paths and directory list at the top. |
| `myip` | Shows your public IP with location, ASN and timezone (via ipinfo.io). |

`check_ping` and `check_abuse` use strict mode (`set -euo pipefail`), `getopts` argument parsing, input validation and `trap` cleanup.

## License

MIT
