# ff2pass

Access Firefox saved logins (the new `logins.db` / JWE format) on demand:

- **CLI** — `ff2pass get <host>` prints the saved login(s)/password(s) for a site directly from Firefox's profile, without copying credentials anywhere.
- **Local HTTP API** (optional) — `ff2pass --serve` exposes the same data on `127.0.0.1` with a bearer token, on demand.
- **Sync to `pass`** (optional) — `ff2pass` / `ff2pass --watch` mirrors logins into a `pass` store in passff-compatible format (`<password>\nlogin: ...\nurl: ...`), idempotently.

All modes read the live Firefox profile on each call — nothing is persisted, no daemon is required.

## How it works

- Firefox (new login storage) keeps saved logins in `<profile>/logins.db` (SQLite table `loginsL`).
  The username/password pair is stored JWE-encrypted in the `secFields` column
  (`{"alg":"dir","enc":"A256GCM"}`, payload `{"u":..,"p":..}`).
- The AES-256 content-encryption key is an NSS "fixed" symmetric key named
  `as-logins-key`, stored in `<profile>/key4.db` (NSS softtoken).
- ff2pass copies the needed key material to a private temp dir, initialises NSS
  via `libnss3` (ctypes), extracts the key (`PK11_ListFixedKeysInSlot` →
  wrap/unwrap → `PK11_ExtractKeyValue`), then decrypts `secFields` with AES-GCM.
- Key extraction runs in a short-lived child process, because NSS cannot be
  re-initialised after `NSS_Shutdown` in the same process. The key is passed back
  over an anonymous pipe and never written to disk or stdout.
- If the profile has a **Primary Password**, the NSS token stays locked and
  ff2pass reports an error; unlock the profile in Firefox first.

## Requirements

- Linux (x86_64)
- Python 3.9+
- `libnss3` (NSS shared library, e.g. `libnss3` package)
- [PyCryptodome](https://pypi.org/project/pycryptodome/) (`python3 -c "from Crypto.Cipher import AES"`)

## Install

```sh
install -m 0755 ff2pass ~/.local/bin/ff2pass
# optional: make sure ~/.local/bin is in PATH
```

## Usage

```sh
ff2pass hosts                                # list hosts with saved logins (no passwords)
ff2pass get ummalife.com                     # all saved logins for a host (human readable)
ff2pass get ummalife.com --json              # JSON: [{"host","login","password","url"}, ...]
ff2pass get ummalife.com --field login       # print one field (host|login|password|url)
ff2pass get ummalife.com --first --field password
ff2pass get https://ummalife.com             # URL is accepted, host is extracted
```
`get` matches the exact host or any subdomain (`example.com` also matches `sub.example.com`);
exit code is 1 when nothing matched.

Profile selection: by default the tool finds a profile containing `logins.db`
via `profiles.ini` (`~/.config/mozilla/firefox` or `~/.mozilla/firefox`).
Override with `--profile PATH` or a profile directory name.

### Optional: local HTTP API

```sh
ff2pass --profile ~/.config/mozilla/firefox/<profile> --serve=8765
```
Listens on `127.0.0.1` only. A random token is created in
`~/.config/ff2pass/api-token` (mode 600) on first start.

Endpoints (GET, JSON, `Authorization: Bearer <token>`):

| Endpoint | Description |
|---|---|
| `/healthz` | health check, no auth |
| `/hosts` | list hosts |
| `/logins?host=example.com` | all matching logins |
| `/login?host=example.com` | first matching login |
| `/logins?url=https://example.com` | match by URL |
| `/logins?q=substr` | filter by host/login |

Cache: 5 seconds, invalidated by the `logins.db` fingerprint.

### Optional: sync into `pass`

```sh
ff2pass --dry-run -v          # preview (no writes)
ff2pass                       # one-shot sync into pass:firefox/<host>/<login>
ff2pass --watch=5             # keep running, sync on changes
ff2pass --prune               # also remove entries deleted in Firefox
```
Writes passff-compatible entries (line 1 = password, then `login:` and `url:`),
keeps a state file in `~/.local/share/ff2pass/state.json` (paths/hashes only) and
is idempotent: it only calls `pass insert` when Firefox-side data changed.

## Security notes

- Passwords are never printed in logs; the CLI prints them only to stdout when asked (`get`, `--field password`, `--json`).
- Temporary profile copies (key4.db / logins.db) are created in 0700 directories and removed afterwards.
- The HTTP API binds to `127.0.0.1` and requires a bearer token.
- `--profile` accepts any directory containing `logins.db`; only your own profile is intended.

## Limitations

- Works with the new `logins.db` format (Firefox with Rust login storage). The legacy `logins.json`
  format is not supported by this tool.
- NSS must be able to unlock the token (no Primary Password, or unlocked in Firefox).
- Profile files are copied to a temp dir before reading, so it is safe while Firefox is running.

## License

MIT — see [LICENSE](LICENSE).
