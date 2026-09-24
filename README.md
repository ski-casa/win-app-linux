# win-app-linux

Connect to **Azure Virtual Desktop (AVD)** from Linux with **FreeRDP 3** and a **CAC / smart card** —
the part the Windows-only *Windows App* client doesn't cover. One self-contained Python script that
works with both **Azure Government** (`*.wvd.azure.us`) and **commercial** (`*.wvd.microsoft.com`)
workspaces; the cloud is detected automatically from your `.rdpw` file.

It exists because, out of the box, native RDP clients on Linux don't reach a modern AVD host pool
that uses Entra ID sign-in + an ARM gateway + a smart card. This script wires up the pieces that are
otherwise missing, **without weakening TLS**.

> Not affiliated with or endorsed by Microsoft or any government agency. Provided as-is (MIT).
> Use only on systems and accounts you are authorized to access, and follow your organization's policies.

## What it does

At connect time it:

1. **Verifies the gateway's TLS certificate** with OpenSSL (chain + hostname), then hands FreeRDP the
   verified SHA-256 fingerprint. This works around a FreeRDP 3.31 bug where the gateway's valid
   wildcard certificate (`*.wvd.azure.us` / `*.wvd.microsoft.com`) fails name-matching — **without**
   resorting to `/cert:ignore`. An invalid chain or wrong hostname aborts the connection.
2. **Runs the Entra CAC sign-in(s) in Chrome/Edge** and captures the returned authorization codes
   automatically (from the browser's history, with a clipboard/manual fallback), feeding them to
   FreeRDP so you never copy-paste long URLs.
3. **Handles the one-time per-host consent** ("Allow remote desktop connection?", `AADSTS50206`) by
   retrying that sign-in with the consent page.
4. Uses the correct **sovereign-cloud endpoints** for Government (`login.microsoftonline.us`) while
   keeping the OAuth redirect on the only URI registered for the AVD client, so sign-in succeeds
   where stock FreeRDP fails with `AADSTS50011`.

## Requirements

- A Debian/Ubuntu-based distro (tested on **Zorin OS 18.1 / Ubuntu 24.04 "noble"**, FreeRDP **3.31**).
- **FreeRDP 3** (`xfreerdp3`), PC/SC + OpenSC for the smart card, and `libnss3-tools` — all installed
  by `--install`.
- **Google Chrome or Microsoft Edge** with the OpenSC module registered (the CAC sign-in happens in
  the browser; Firefox is not supported for this). `--install` registers it.
- A CAC/PIV reader that works locally (`pkcs11-tool ... -O --type cert` lists your certificates).
- `python3` and `openssl` (present by default).

## Install

```bash
# from a clone or a downloaded copy:
python3 win-app-linux --install
```

This verifies/installs the apt packages, registers the OpenSC CAC module for Chrome/Edge, and copies
the launcher to `~/.local/bin/win-app-linux`. It is idempotent — safe to re-run.

Make sure `~/.local/bin` is on your `PATH` (default on Ubuntu; check with `echo $PATH`).

## Get your workspace file (`.rdpw`)

1. In Chrome, open your AVD web client (e.g. `https://rdweb.wvd.azure.us/arm/webclient/index.html`
   for Gov, or `https://client.wvd.microsoft.com/arm/webclient/index.html` for commercial) and sign
   in with your CAC.
2. **Settings** (gear) → **Resources Launch Method** → **Download the rdp file**.
3. Click your desktop tile; the browser saves a `.rdpw`. Keep it somewhere private — it contains your
   tenant/gateway identifiers. **Never commit it to source control.**

## Usage

```bash
win-app-linux ~/path/to/workspace.rdpw          # cloud auto-detected from the file
win-app-linux --rdpw ~/path/to/workspace.rdpw   # same, explicit flag (--rdpfile also works)
win-app-linux workspace.rdpw -- /window         # pass extra options to FreeRDP after --
win-app-linux --check workspace.rdpw            # verify prerequisites + gateway cert, no connect
```

Stay at the keyboard: a Chrome tab opens for the gateway sign-in (bounces straight through if you're
already signed in), then a second tab for the session host — click **Allow** if Entra asks. The
desktop window opens once connected.

### Options

| Flag | Meaning |
|---|---|
| `--install`, `--build` | Install dependencies + CAC module and install the launcher. |
| `--rdpw`, `--rdpfile FILE` | The `.rdpw` workspace file (or pass it positionally). |
| `-g`, `--gov` | Force Azure Government (default: auto-detect from the file). |
| `-c`, `--comm` | Force commercial Azure. |
| `-b`, `--gov-scope` | Request the Gov AVD resource scope (only if the token step fails). |
| `--check` | Verify prerequisites and the gateway certificate; do not connect. |
| `--debug` | Run FreeRDP at DEBUG level. **Logs sign-in tokens** — troubleshooting only; delete the log after. |
| `--` | Everything after `--` is passed through to `xfreerdp3` (e.g. `/window`, `/sound`). |

The session's FreeRDP output is saved under `~/.cache/win-app-linux/` (no secrets at the default log
level).

## Troubleshooting

| You see | Meaning | Do |
|---|---|---|
| `TLS certificate FAILED CA/hostname verification` | Gateway cert didn't validate. | Don't bypass. Check the network path (proxy/inspection) and retry. |
| `AADSTS70008 … code … expired` | Sign-in code used too slowly. | Run it again. |
| `AADSTS50206 … not consented` | Per-host consent needed. | It retries automatically; click **Allow**. |
| No window, no error for >1 min (first run after a network change) | Transient gateway stall. | Ctrl-C and run again; the retry usually connects in ~10 s. |
| `sign-in ... waiting for the redirect` times out | Browser didn't reach the blank redirect page. | Finish the sign-in; on the blank page press **Ctrl+L, Ctrl+C**, or paste the URL at the prompt. |
| `ERRINFO_RPC_INITIATED_DISCONNECT` a minute after connecting | The **server** ended the session (host quarantined, or another client took over). | Not a client issue. |

## How it works (why each step is needed)

- **Sovereign endpoints.** Stock FreeRDP assumes the commercial cloud. For a Gov workspace the script
  passes `/azure:ad:login.microsoftonline.us,tenantid:common,avd-access:<commercial nativeclient>` —
  the Gov authority for sign-in/tokens, but the *commercial* redirect URI (the only one registered for
  the AVD public client `a85cf173-…`; a `.us` redirect gives `AADSTS50011`). Commercial workspaces use
  FreeRDP's defaults.
- **Wildcard-cert workaround.** Ubuntu's FreeRDP 3.31 (built `WITH_URIPARSER=OFF`) matches certificate
  names with a regex that has no `*`, so a valid wildcard gateway cert looks like a mismatch and TOFU
  prompts forever. The script verifies the chain + hostname with OpenSSL and pins the verified
  fingerprint. Nothing is skipped.
- **Timing.** FreeRDP opens the gateway connection before it prompts for sign-in, and the gateway
  drops that idle connection within a couple of minutes. The script signs in **first** (the URL is
  deterministic) so the code is ready the instant FreeRDP asks.
- **Consent.** Entra requires a one-time per-session-host consent that FreeRDP can't display; the
  script re-runs that sign-in with the consent page.

Upstream, [FreeRDP PR #13329](https://github.com/FreeRDP/FreeRDP/pull/13329) will add
`/gateway:cloud:usgov`; until it lands and ships in your distro, this script bridges the gap.

## Security

- TLS certificate verification is always enforced (OpenSSL chain + hostname); `/cert:ignore` is never
  used. The session host's certificate uses FreeRDP's normal first-use pinning.
- No tokens are written to disk at the default log level. The single-use sign-in codes live only in
  your browser history and expire within minutes.
- `.rdpw` files, `.rdp` files, and logs are git-ignored so they can't be committed by accident.

## Limitations

- Debian/Ubuntu-family only (uses `apt`/`dpkg`). Adapting the `--install` step to another distro is
  straightforward.
- The browser CAC module is set up for Chrome/Edge; Firefox is not wired up.
- Multi-monitor: the desktop spans all displays by default (as the `.rdpw` requests); add `-- /window`
  for a single window.

## License

MIT — see [LICENSE](LICENSE).
