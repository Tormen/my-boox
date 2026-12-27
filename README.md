# my-boox

Send, list, and delete files on an Onyx BOOX e-ink device via BOOXDrop —
from the command line.

A single Python script, plus `my_term.py` of
[my-term](https://github.com/Tormen/my-term), which asks its one question at
the terminal. No manual dependency installation: on first run it creates its
own virtualenv (under `~/.python.venv/my-boox`) and installs everything it
needs into it, then re-execs itself under that interpreter.

## v3.0 — breaking change, no backwards compatibility

Earlier versions read and wrote Onyx's legacy `api/1/push/message` listing.
That listing is confirmed to drift out of sync with reality — it keeps
showing files long after they're genuinely deleted, and at least one file
had a completely different id there than its real delivery-layer document.

**v3.0 drops `push/message` entirely** and reads/writes `/neocloud/`
directly (the actual Couchbase Sync Gateway instance that drives real
device delivery), backed by a small local cache so `ls` stays fast. IDs
from a v2.x `ls` do not work with this version.

**If you used an earlier version, run the one-time cleanup first**
(see [Migrating from v2.x](#migrating-from-v2x) below) before switching.

## Origin

This started as a shell wrapper around
[hrw/onyx-send2boox](https://github.com/hrw/onyx-send2boox) (MIT licensed,
© 2022 Marcin Juszkiewicz), then absorbed and rewrote that project's logic
directly (its `boox.py`, `send_file.py`, `obtain_token.py`,
`request_verification_code.py`, and `delete_files.py`) into one file.

Notable fixes and discoveries along the way:

- **Proper auth-failure detection.** The upstream code assumed a response
  shape and blew up with a raw `TypeError: 'NoneType' object is not
  subscriptable` on any auth failure — and, due to a logic bug, an
  explicitly-passed fresh verification code was silently ignored in favor
  of whatever stale token was already stored, meaning a "fresh
  login" could never actually happen. `my-boox` checks the HTTP status and
  the API's own `result_code` field, raises a specific exception on real
  auth failure, and always honors an explicit code over a stored token.
- **Automatic re-authentication.** On an auth failure, it requests a fresh
  verification code, prompts you for it, obtains a new token, saves it in its [state](#state), and
  retries the action once.
- **The exact call sequence the BOOXDrop web client uses**, taken from HAR
  captures of a working browser upload and delete:

  | command | sequence |
  | --- | --- |
  | `send` | OSS upload (https) → `_bulk_docs` (`new_edits=false`) → `push/saveAndPush` **with `cbMsg`** naming that document |
  | `del` | `_bulk_docs` tombstone → `push/message/batchDelete` with the same id |

  Both halves of each are load-bearing:

  - **`cbMsg` on `saveAndPush`** is what makes the server *adopt* the
    document we just wrote instead of registering a second one of its own.
    Omitting it produced two `/neocloud/` documents per file (two rows in
    the web UI, one row here only because `ls` grouped them) — and a
    delete that removed one and left the other. With it, one file is one
    document, exactly as in the browser.
  - **`batchDelete`** removes the paired push-message record. The
    `/neocloud/` tombstone alone leaves it behind.

  Files sent by a pre-v4.0 `my-boox` still carry that stray second
  document. `ls` groups by (name, size) so they show as one row, and `del`
  expands each id to its whole group, so both go.
- **Bulk endpoints everywhere they exist (v4.1).** Wall-clock time is
  dominated by `api_pacing_seconds` (1.5s between requests, which is what
  keeps Onyx's backend from throwing `504`s), so the win is making fewer
  requests rather than pacing them harder:

  | command | before | now |
  | --- | --- | --- |
  | `ls`, N new/changed docs | `3 + N` | `1` warm, `3` cold |
  | `del`, N ids | `1 + 3N` | `3` |
  | `send`, N files | `~5N` | `N + 4` |

  - `_changes?include_docs=true` returns every document body inline, so
    the per-document `GET` is gone. (`_bulk_get`, which the browser uses,
    answers as `multipart/mixed` — HTTP 406 in the capture — and would
    need a MIME parser for the same data.)
  - `_bulk_docs` takes the whole batch in one request, for both the
    document writes on `send` and the tombstones on `del`; `batchDelete`
    already took an `ids` list. Neither sends the `_revs_diff` the browser
    posts first: it is a read-only query ("which of these revisions do you
    not already have?") whose answer we discard, so it cannot affect the
    write — and it was measured costing 18s of a 28s send when it hit a
    cold-cache 504. It is left commented in `write_docs_batch`, because it
    *is* what the browser does: if a delivery problem ever traces back to
    this, put it back first.
  - `uid` and the sync-gateway session are cached in the local cache file
    (never the token itself — only an 8-character tail, to key the entry),
    so a warm `ls` is a **single** request. A rejected session is refetched
    once automatically rather than failing the command.
  - `users/getDevice` and `im/getSig` run once per run, not once per file.
  - `_changes` is bounded with `limit=1000` (as the browser bounds it) and
    paged until a short page arrives. Steady state is still one request:
    nothing changed, so the first page is empty and short.

  The gateway intermittently hangs ~15s on a `_changes` and returns `504`.
  A retry after the normal backoff answers in ~0.13s. Retrying
  **immediately** was tried and measured *worse* — the immediate attempt
  hung for another full ~15s and `504`d, and only the one after a pause
  succeeded — so every retry waits, including the first. Bounding the feed
  with `limit` did not demonstrably stop the hang either; it is kept
  because it matches the browser and caps how much work one request can
  ask for. The hang is server-side and self-healing; worst case is ~18s.

  Measured against a live account: 3-file `send` 15.7s, cold `ls` 3.7s,
  warm `ls` 0.57s, 3-file `del` 3 requests. Sent files were confirmed to
  appear on the device and to vanish again after `del`.
- **A central pacing/retry layer.** Every outgoing request — across `send`,
  `ls`, and `del` alike — goes through one function that paces requests and
  retries transient failures (`502`/`503`/`504`, connection errors,
  timeouts — these happen even in the real web client) with backoff,
  configurable via `api_pacing_seconds`/`api_retry_attempts`/
  `api_retry_delay_seconds`.
- **`/neocloud/` as the sole source of truth for `ls`/`del` (v3.0).**
  Cross-checking against Onyx's legacy `push/message` listing repeatedly
  surfaced divergence — entries that were actually already deleted, and at
  least one file whose legacy id didn't match its real `/neocloud/`
  document id at all. Rather than keep patching around that with fallback
  reconciliation logic, v3.0 reads and writes `/neocloud/` directly via a
  local incremental cache for listing and deletion, so there's nothing
  left to diverge from. `send` still also calls `saveAndPush`, per above —
  that one, unlike the listing, is genuinely load-bearing.

## Cross-check: the official Windows client

The protocol above was independently confirmed against Onyx's own desktop
client, `Send2Boox-0.2.6-win-x64.exe`, by unpacking it: NSIS installer →
`$PLUGINSDIR/app-64.7z` → `resources/app.asar` → Vue/Vite bundles under
`dist/assets/`. It is an Electron app (`boox-desktop` 0.2.6) using axios,
PouchDB and Aliyun's browser OSS SDK; all sync logic lives in the
renderer, none of it in the Electron main process.

Its send path, one file at a time, strictly sequential:

1. Client-side gates: storage quota (`storage_limit - storage_used`),
   ≤200 MB per file, filename under 254 UTF-8 bytes, ≤30 files per batch.
2. `resourceKey = <uid>/push/<uuid>.<ext>`, bucket `onyx-cloud`.
3. `OSS.multipartUpload`, with STS credentials from `config/stss` (cached
   300s, auto-refreshed every 10 minutes) and region/bucket from
   `config/buckets`. my-boox uses a single PUT instead (any size up to
   5 GB): the STS policy denies `ListParts`, which oss2's resumable
   multipart upload calls for every file over 10 MB.
4. `OSS.signatureUrl(key, {expires: 10000, response: {"content-disposition":
   "attachment"}})` — that pre-signed URL is what goes into the document.
5. Name collision check against the local PouchDB, renaming to
   `base(1).ext`, `base(2).ext`, … on a hit.
6. `PouchDB.put` of the message document, then
   `replicate.to(<server>/neocloud)` — which is `_revs_diff` followed by
   `_bulk_docs` with `new_edits=false` on the wire.
7. `push/saveAndPush` with `{data: {name, resourceDisplayName, resourceKey,
   bucket, resourceType, title, parent: null}, cbMsg: {id, rev}}`, the
   `id`/`rev` being the PouchDB write's result.

Every load-bearing step matches `my-boox`, `cbMsg` included. Points worth
recording:

- **`md5` is always empty.** The document model carries an `md5` field, but
  the client never computes one, so the server does not require it.
- **Name collisions are renamed, not replaced.** The desktop client turns a
  second `foo.pdf` into `foo(1).pdf`; `my-boox` replaces the existing file
  (`send` since v5.6, `--force` to override). A deliberate divergence.
- **One file at a time.** The desktop client uploads and replicates each
  file in its own round trip; `my-boox` puts the whole batch into a single
  `_bulk_docs`.
- **Re-push skips `saveAndPush`.** Re-sending an *already registered*
  document regenerates the signed URL, bumps `updatedAt`, and does
  `put` + `replicate.to` — no `saveAndPush`. It is still called for every
  genuinely new file, so `saveAndPush` is a one-time registration per
  document, not a per-delivery trigger. `my-boox` has no re-push command;
  if one is ever added, this is the sequence it should follow.
- **Auth**: `Authorization: Bearer <token>` on `api/1/*`; the
  `users/syncToken` cookie scoped to `/neocloud` — same split `my-boox`
  uses.
- **Server discovery**: `index1..5.send2boox.com` (zh locale) or
  `index1..5.boox.com` (elsewhere), `/api/1/serverInfos`, first responder
  wins and is cached.

The desktop client also has a second, entirely separate LAN path: a
WebSocket at `wss://<server>/share/<uid>` announces devices on the local
network, and picking one just opens the device's own on-board web uploader
in an iframe. No cloud, no `/neocloud/`, nothing `my-boox` shares with it.

## Install

Clone my-term and my-boox into one folder — `my_term.py` here is a link to
`../my-term/my_term.py` — and link `my-boox` into a folder on `PATH`; it
finds `my_term.py` through the link:

```sh
git clone https://github.com/Tormen/my-term
git clone https://github.com/Tormen/my-boox
ln -s "$PWD/my-boox/my-boox" /usr/local/bin/
```

A copy works too, with `my_term.py` beside it or in `../lib/my-boox/`.
Without it everything runs until the emailed code has to be asked for: that
exits `203`, before a code is requested.

The first run sets up `~/.python.venv/my-boox` automatically (installs
`requests` and `oss2` into it) and re-execs itself under it. Every run
after that is instant.

### Firewall rules (`--install`)

On macOS with Little Snitch (or any firewall tool implementing the contract
below), run as root so `my-boox` is never held at a connection alert:

```sh
sudo my-boox --install
```

`--install` writes outgoing `tcp/443` allow rules for `my-boox`'s venv
Python (if present) and base Python to:

- the configured `cloud` host (`eur.boox.com` or `push.boox.com`, `--host`)
- the BOOXDrop OSS upload endpoint (`aliyuncs.com`, covering `*.aliyuncs.com`)

together with each rule's `any via <python>` twin (so runs launched from a
terminal, IDE, or agent session are covered as well). Without a firewall
tool on `PATH` (or with `firewall_cli =` empty), `--install` needs no root,
prints the Python paths and endpoints to allow, and exits `0`.

#### Firewall tool contract (`firewall_cli`)

`firewall_cli` in `[default]` names the program `--install` calls (default
`my-little-snitch`, looked up on `PATH`; empty disables rule writing). One
implementation is [my-little-snitch](https://github.com/Tormen/my-little-snitch).
For each Python interpreter and each endpoint, `my-boox --install` invokes:

```sh
<firewall_cli> allow go <python> <remote> [--host] --port 443 --owner <user>
<firewall_cli> allow go any <remote> [--host] --port 443 --via <python> --owner <user>
```

with stdin `/dev/null` and a 120 s timeout (`--host` is passed for the
configured cloud host, omitted for the `aliyuncs.com` domain). Exit `0`
means the rule is in place (lines containing `already there` mark an
idempotent run; lines mentioning `deny` or `removing ` are forwarded to the
output); any non-zero exit aborts `--install` with exit `208` and prints
the failing command and its output on stderr.

## Migrating from v2.x

Run the one-time cleanup script once, before using v3.0 for the first
time. It deletes every live `/neocloud/` document and everything
`push/message` still lists (both are wiped, since v3.0 doesn't track a
mapping between the two), so you start from a genuinely empty, clean
account rather than mixing old and new bookkeeping:

```sh
~/.python.venv/my-boox/bin/python3 cleanup_v3_migration.py "$(my-boox --config)"
```

**This permanently deletes data from your Onyx account — review the
script first.** It also removes the old `<config>.neocloud-state.json`
file, which v3.0 doesn't use.

## Configure

```sh
my-boox --create-config              # print a template to stdout
my-boox --create-config ~/.my-boox.conf # write it to a specific path
```

Template:

```ini
[default]
email =
cloud = eur.boox.com
api_pacing_seconds = 1.5
api_retry_attempts = 5
api_retry_delays_seconds = 3, 5, 10
api_retry_delays_repeat_seconds = 3, 10
api_timeout_seconds = 30.0
on_duplicate_name = replace
force_send = false
send_skip_optional_calls = false
firewall_cli = my-little-snitch
run_as_user =
note_command =
```

Fill in `email` with the address tied to your Onyx account. `cloud` is your
BOOXDrop server region (`eur.boox.com` for EU, `push.boox.com` for US/VN).
`my-boox` only reads the config, so it may sit where you cannot write — a
site's offer directory, say; what it writes is its [state](#state).

- `api_pacing_seconds` — minimum interval between **any** two requests this
  tool makes (`send`, `ls`, `del` alike, and every request within each of
  them). Onyx's backend throws more `502`/`503`/`504` errors under
  back-to-back requests; this reduces how often that happens. `0` disables
  pacing.
- `api_retry_attempts` — how many times to retry any single request after a
  transient server error (`502`/`503`/`504`, connection errors, timeouts)
  before giving up on it. Default `5`: the gateway 504s at random, and a run
  was observed losing three consecutive attempts on a request that a
  neighbouring run answered in 0.12s. Each lost attempt costs ~15s.
- `api_retry_delays_seconds` / `api_retry_delays_repeat_seconds` — pauses
  before each retry: the first list opens, the second repeats once it is
  exhausted. Defaults `3, 5, 10` then `3, 10`, giving 3, 5, 10, 3, 10, …
  rather than a backoff that grows without bound. Retrying with **no** pause
  was measured to simply hang again, so the pause is load-bearing. The older
  single-valued `api_retry_delay_seconds` is still honoured as a fallback.

  Retries are announced on stderr **without** `-D`, with how long the failed
  attempt took, so a slow run explains itself and you can Ctrl+C out of it:

  ```
  my-boox: HTTP 504 from …/_changes -- attempt 1/5 failed after 15s; retrying in 3s...  (Ctrl-C to stop)
  ```
- `api_timeout_seconds` — how long to wait for one request before giving up.
  Default `30.0`, and **lowering it is a trap**. When `/neocloud/_changes`
  misses its server-side cache — reliably the **first read after a write** —
  the gateway hangs ~15s, returns `504`, and a retry then answers in ~0.13s:
  receiving that `504` is what marks the work finished. Hanging up at 8s was
  measured and is strictly worse — the upstream keeps grinding, every retry
  hits the same cold cache, and the call fails after burning the whole retry
  budget.

  Only **safe** calls are retried. `push/saveAndPush` and the two
  verification-code calls are never replayed automatically: a `504` means the
  gateway stopped waiting, not that the server did nothing, so a blind retry
  could register the same push twice. Those failures say so and point you at
  `my-boox ls`.
- `on_duplicate_name` — what `send` does when a file's name is already on
  the device. Names are compared **case-insensitively** (`Report.pdf` and
  `report.pdf` are the same file).

  | value | behaviour |
  | --- | --- |
  | `replace` *(default)* | upload the new copy, then remove the old one — unless it is byte-for-byte identical, in which case nothing is transferred |
  | `keep-both` | upload regardless; both copies stay |
  | `skip` | leave the device alone, do not upload |

  Under `replace`, a file identical to the copy already there is reported
  `unchanged:` and skipped entirely, so

  ```sh
  my-boox send 0*/*.pdf
  ```

  re-sends only what actually changed. Identity is a content hash recorded
  when the file was sent — the server keeps its `md5` field empty, so it
  cannot tell us. Files sent by an older `my-boox` or through the web UI have
  no recorded hash and are re-sent once, which records it. The hash survives
  cache refreshes; deleting the cache costs one full re-send.

  `--force` (or `force_send = true`) uploads regardless. Hashing only happens
  when a candidate matches on size, so a run over unchanged files reads only
  the files that could plausibly still match.

  Under `replace` the old copy is removed **only after** the new one is
  registered, so a failed send never leaves you with neither. If the removal
  itself fails you keep a duplicate — untidy, not lossy — and `send` says so.

  This replaces the old skip-on-(name, size) behaviour, which could silently
  do nothing for an explicit `send` and false-matched a *different* file that
  happened to share a name and a byte count — e.g. the same report name in
  two directories. The older boolean `duplicate_check_on_send` is still read:
  `false` maps to `keep-both`.
- `send_skip_optional_calls` — `true`/`false`, default `false`. `send`
  makes two calls (`users/getDevice`, `im/getSig`) whose responses are
  discarded; they exist only because the upstream project mirrored the web
  client's sequence. Setting this `true` skips them, saving two requests
  (and two pacing intervals) per file. **Unverified** — a similarly
  redundant-looking call (`saveAndPush`) turned out to be required for
  delivery, so test on-device before trusting it for a real batch.
- `firewall_cli` — firewall command called by `--install` (default
  `my-little-snitch`, looked up on `PATH`). Set to empty to skip rule
  writing; see [Firewall tool contract](#firewall-tool-contract-firewall_cli).
- `run_as_user` — target user for `--install` rule ownership (`--owner`)
  and venv lookup when running as root. When empty (default), `--install`
  uses `MY_USER` from `/LINKS/default/site.conf`, else `SUDO_USER`.
- `note_command` — shell command given each note written at the
  [question for the code](#the-question-for-the-code), as its last argument,
  e.g. `note_command = my-notes add`. Empty (default): the note is only
  printed.

### Config file search order

`my-boox` looks for its config in this order:

0. `$MY_BOOX_CONFIG`, if set and non-empty — wins outright
1. `<CONFIG_SEARCH_DIR>/my-boox.conf`, then `<CONFIG_SEARCH_DIR>/my-boox` —
   only when the site file names a `CONFIG_SEARCH_DIR` (see below)
2. `~/.my-boox.conf` — **dot-prefixed**, home only
3. `/etc/my-boox.conf`
4. `/usr/local/etc/my-boox.conf`

First match wins; running a command with no config anywhere exits `206` and
offers the places to write one, most common first. A `--config PATH` naming
a file that doesn't exist also exits `206` rather than silently falling back
to the search.

### Site file

`/LINKS/default/site.conf`, when it exists, is read before the config. It
holds plain `KEY="value"` lines — parsed, never run — shared by every tool
of a site. `my-boox` uses four of them:

- `DATA_BASE_DIR` — where the [state](#state) lives (default `/var/db`)
- `CONFIG_SEARCH_DIR` — searched first, as above
- `CONFIG_OFFER_DIR` — offered first when no config is found, with
  `CONFIG_OFFER_NOTE` beside it (only while `CONFIG_SEARCH_DIR` is searched)
- `MY_USER` — target user for `--install` when run as root without
  `run_as_user` in the config

Without the file, the search and offer steps are skipped and the state is
under `/var/db`. A file that is there but unreadable, or holds anything but
plain `KEY="value"` lines, exits `207`. Environment variables of these names
are never read.

Check where it's currently resolving to:

```sh
my-boox --config
```

Or point at a specific file for one run:

```sh
my-boox --config /path/to/other.ini ls
```

## State

What `my-boox` writes lives in `<DATA_BASE_DIR>/<user>/my-boox/`, `<user>`
being the account it runs as (directory `0700`, files `0600`):

| file | holds |
| --- | --- |
| `token` | the account token, written the first time you go through the re-auth prompt and on every refresh. A full credential: anything that can read it can send to and delete from your device. |
| `cache.json` | the [local cache](#local-cache) |
| `notes/` | images pasted into a note; the note names their paths |

## Local cache

`<DATA_BASE_DIR>/<user>/my-boox/cache.json` mirrors `/neocloud/`'s
contents. `ls` refreshes it incrementally on every call — one cheap
`_changes` request covering everything since the last known cursor, then a
body fetch only for genuinely new or changed documents. The first `ls`
after a clean slate pays the cost of fetching every file's body once;
every call after that is cheap. Delete the cache file (or empty its `"docs"` object,
keeping `"last_seq": "0"`) to force a full resync from scratch.

`del` and `send` both update the cache directly rather than waiting for
the next `ls`, so it stays accurate across a session.

The file itself is JSON shaped like:

```json
{
  "last_seq": "<opaque _changes cursor, don't edit>",
  "docs": {
    "<32-char hex neocloud document id>": {
      "name": "<original filename>",
      "size": 123456,
      "rev": "<current CouchDB-style revision, e.g. '1-abcdef...'>",
      "createdAt": 1785761145930,
      "updatedAt": 1785761145930
    }
  }
}
```

`createdAt`/`updatedAt` are millisecond epoch timestamps and may be `null`
for entries the cache hasn't fully synced yet.

## Use

```sh
my-boox send some-document.pdf
my-boox send a.pdf b.pdf c.pdf        # multiple files in one call
my-boox ls
my-boox del <id>
my-boox del <id1> <id2>
```

With multiple files, `send` keeps going even if one fails (missing file,
transient server error, etc.) — failures are summarized at the end and the
exit code is nonzero if anything didn't make it, but the rest of the batch
still gets sent.

`del` processes each id independently, printing `deleted: <id>` as soon as
it's done. If one fails (even after retries), the rest of the batch still
goes ahead rather than aborting, with a summary and nonzero exit code at
the end if anything genuinely failed. A "not found" result is genuinely
ambiguous between "already deleted" (common if you re-run `del` on the
same id) and "never existed" — a deleted document returns the same `404`
as one that never was — `del` won't overclaim which.

Add `-D`/`--debug` to any command to see the raw JSON of every API call on
stderr.

### The question for the code

When the token is missing or rejected, `my-boox` mails a code and asks:

```
Check user@example.com for the 6-digit code, then enter it ([w]rite, [b]ack):
```

| typed, then Enter | does |
| --- | --- |
| the code | goes on with the command |
| `w` | opens an editor for a note (Ctrl-S saves it), then asks again |
| `b` | the same, then leaves with no code entered (exit `205`); with nothing written it asks again |
| nothing, or Esc alone | leaves with no code entered (exit `205`) |

A note is printed, and given to `note_command` when one is
[configured](#configure).

## Version

```sh
my-boox --version
```

Prints the release the bytes are based on, whether they are it, and a build
id (the first 12 hex of the file's SHA-256), so two installs are compared by
running `--version` on each:

```
my-boox v3.1 (ce0c64a: the v3.1 release commit, build 1a2b3c4d5e6f)
my-boox v3.1+3 (ce0c64a..a1b2c3d: 3 commit(s) past the v3.1 release, unreleased, build 1a2b3c4d5e6f)
my-boox v3.1 (commit a2d16db, build 1a2b3c4d5e6f)
```

The release commit is the last commit that changed the `VERSION` line (a
release need not be tagged). Commits past it are counted only in a checkout
of this repository itself; a copy elsewhere -- without git, or inside
another repository -- prints the commit stamped at its release
(`SCRIPT_COMMIT`).

## Type checking

`pyright` in strict mode, clean:

```sh
pyright            # 0 errors, 0 warnings, 0 informations
```

`my-boox.py` is a symlink to the extensionless `my-boox`, because pyright
only analyses `.py` files.

Four inference-only rules (`reportUnknown{Variable,Member,Argument,Lambda}Type`)
are relaxed in `pyrightconfig.json`. Everything this script handles is JSON
from an API that makes no guarantees about its own fields — sizes and
timestamps arrive as numbers *or* strings, which is exactly the crash that
`_as_int` exists for — so modelling the payloads as `TypedDict`s would encode
promises the server does not keep. Every rule that catches a real defect
(unbound locals, `Optional` access, bad arguments, redeclarations) stays at
strict's default and reports zero.

## Exit codes

| Code | Meaning |
| --- | --- |
| 201 | wrong usage / missing arg / unknown command / refused to overwrite an existing file |
| 202 | `send`: every failure was a locally missing file (if anything else failed too, 204 wins) |
| 203 | a dependency is missing: `requests` or `oss2` (the managed venv is absent or half-built), or `my_term.py` when the emailed code has to be asked for |
| 204 | action failed even after re-auth retry, or a file failed to upload |
| 205 | re-auth step itself failed (no email configured, no code entered, stdin not a terminal, or the request-code/obtain-token call failed) |
| 206 | no config file found, or the `--config PATH` given does not exist |
| 207 | `/LINKS/default/site.conf` is there but unreadable, or holds a line that is not a plain `KEY="value"` |
| 208 | `--install` failed (needs root, unknown target user, or `firewall_cli` failed) |
| 130 | interrupted with Ctrl-C |

## License

MIT — see [LICENSE](LICENSE). Retains the original copyright notice from
`hrw/onyx-send2boox`, whose logic this project is substantially based on
and was rewritten from.
