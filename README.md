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

- A supported distro family (`--install` detects it from `/etc/os-release`):
  - **Debian/Ubuntu** (`apt`) — tested on **Zorin OS 18.1 / Ubuntu 24.04 "noble"**, FreeRDP **3.31**
    (from `noble-updates`; the original noble release has 3.5.0, which gets a warning).
  - **RHEL/Fedora/Rocky/Alma** (`dnf`), **openSUSE** (`zypper`), **Arch/Manjaro** (`pacman`) —
    supported by `--install` but **untested**.
  - Immutable rpm-ostree systems (Silverblue, Kinoite, Bazzite) — `--install` prints the
    `rpm-ostree` command to layer the host packages; FreeRDP comes from the Flatpak.
- **FreeRDP 3.31 or newer.** Either the distro's package (`xfreerdp3`, or `xfreerdp` where it's
  shipped unversioned) or the **Flatpak** `com.freerdp.FreeRDP` from Flathub. `--install` uses the
  distro package when the release has one, and falls back to the Flatpak when it doesn't (Ubuntu
  22.04, Debian 12, RHEL 8/9) or when it's FreeRDP 2. FreeRDP 2 is rejected; older 3.x gets a warning.
- PC/SC + OpenSC for the smart card, and the NSS tools — all installed by `--install`.
- **Python 3.7+** and `openssl` (present on every supported release).
- A **Chromium-family browser installed natively** — Google Chrome, Microsoft Edge, Brave, Vivaldi,
  or the distro's Chromium package — with the OpenSC module registered (the CAC sign-in happens in
  the browser; Firefox is not supported for this). `--install` registers it once for all of them.
  **Snap and Flatpak browsers are skipped** (Ubuntu's default Chromium is a snap): they keep their
  history and certificate database inside their sandbox, out of reach.
- A CAC/PIV reader that works locally (`pkcs11-tool ... -O --type cert` lists your certificates).

## Install

```bash
# from a clone or a downloaded copy:
python3 win-app-linux --install
```

This detects the distro family, verifies/installs the packages, makes sure the `pcscd` smart-card
service is running, gets a FreeRDP 3 (distro package, else the Flatpak), registers the OpenSC CAC
module for the browser, and copies the launcher to `~/.local/bin/win-app-linux`. It is idempotent —
safe to re-run.

| Family | FreeRDP package | Other packages |
|---|---|---|
| Debian/Ubuntu | `freerdp3-x11` | `pcscd opensc opensc-pkcs11 libccid libnss3-tools` |
| RHEL/Fedora | `freerdp` | `pcsc-lite pcsc-lite-ccid opensc nss-tools` |
| openSUSE | `freerdp` | `pcsc-lite pcsc-ccid opensc mozilla-nss-tools` |
| Arch | `freerdp` | `pcsclite ccid opensc nss` |

If the FreeRDP package is missing from your release or is FreeRDP 2, `--install` installs the
Flatpak `com.freerdp.FreeRDP` instead (user-level, no root; it installs `flatpak` first if needed).
To use the Flatpak build even where the distro has FreeRDP 3 — for example to get a newer FreeRDP
than the distro's — run `--install --flatpak`, then pass `--flatpak` when connecting.

Your user needs `sudo`. On Debian, if you set a root password during install, your user is not in
the `sudo` group by default: `su -c "usermod -aG sudo $USER"`, then log out and back in.

Make sure `~/.local/bin` is on your `PATH` (default on Ubuntu; check with `echo $PATH`).

## Get your workspace file (`.rdpw`)

```bash
win-app-linux --get-rdpw
```

You need no file to start. Enter your work email or company domain (only the domain is used, to look
up whether it is in Azure Government or commercial Azure), then sign in when the browser opens. If
another organization owns the workspace, enter its domain instead.

The launcher lists the desktops and apps assigned to you, saves the ones you choose under
`~/.local/share/win-app-linux/` with names like `company-Windows-11-Desktop.rdpw`, and prints the
command to connect. The sign-in token is kept in memory only.

This reads the same feed as Microsoft's own clients, which isn't a documented public API, and some
organizations refuse it to unmanaged devices. In that case, get the file from the web client:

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
win-app-linux workspace.rdpw -- /sound          # pass extra options to FreeRDP after --
win-app-linux --check workspace.rdpw            # verify prerequisites + gateway cert, no connect
```

Stay at the keyboard: a Chrome tab opens for the gateway sign-in (bounces straight through if you're
already signed in), then a second tab for the session host — click **Allow** if Entra asks. The
desktop window opens once connected.

### Monitors

Each time you connect, it reads your monitor layout, draws it, and asks which monitors to use:

```text
[win-app-linux] your monitors (* = primary):
    +--------------------++--------------------+
    |         1          ||         2          |
    +--------------------++--------------------+
    +--------------------++--------------------+
    |        3 *         ||         4          |
    +--------------------++--------------------+
[win-app-linux] Which monitors? 0 = all, 1-4 = specific (e.g. 1,2), w = a window [Enter = 0]: 1,2
[win-app-linux] display: monitors 1, 2 — Ctrl+Alt+Enter switches between full screen and a window
```

Monitors are numbered the way you'd read them: left to right, top row first.

| Type | You get |
|---|---|
| `0` | Every monitor. |
| `1,2` | Just those monitors (here, the top row). `1-2` and `1 2` work too. They must touch each other. |
| `3` | One monitor, full screen. |
| `w` | A resizable window. |
| **Enter** | The same as last time, shown in the brackets. |

Your last answer is remembered, so a repeat connection is one keypress. If your monitor layout
changes (a laptop is undocked, say), the default goes back to all monitors. With a single monitor
the question is just full screen or window. When there's no terminal to ask in, such as a desktop
launcher, it uses your last answer without asking.

**While connected:**

- **Ctrl+Alt+Enter** switches between full screen and a window.
- In full screen, a bar at the top of the screen has **minimize**, **restore** and **close**
  buttons. It tucks away after a moment; move the mouse to the top edge to bring it back.

### Options

| Flag | Meaning |
|---|---|
| `--install`, `--build` | Install dependencies + CAC module and install the launcher. |
| `--rdpw`, `--rdpfile FILE` | The `.rdpw` workspace file (or pass it positionally). |
| `--get-rdpw` | Sign in, list the desktops assigned to you, and save the connection files you pick. |
| `--tenant TENANT` | With `--get-rdpw`: the organization that owns the workspace (e.g. `company.com`); asked for otherwise. |
| `-g`, `--gov` | Force Azure Government (default: auto-detect from the file). |
| `-c`, `--comm` | Force commercial Azure. |
| `-u`, `--user USER` | Session-host username, for hosts that ask for a password: `DOMAIN\name` or `you@company.com`. Asked for and remembered if omitted; `none` sends an empty name. |
| `-d`, `--domain DOMAIN` | Session-host domain, if not given as `DOMAIN\name` (default: none). |
| `-b`, `--gov-scope` | Request the Gov AVD resource scope (only if the broker rejects the default token). |
| `--check` | Verify prerequisites and the gateway certificate, and show your monitors; do not connect. |
| `--freerdp PATH` | Use this `xfreerdp` binary (e.g. a build from source). |
| `--flatpak` | Use the Flatpak FreeRDP (`com.freerdp.FreeRDP`) instead of the distro's; with `--install`, install it. |
| `--version` | Show the version and which copy of the script is running. |
| `--debug` | Run FreeRDP at DEBUG level and trace the redirect capture. **Logs sign-in tokens** — troubleshooting only; delete the log after. |
| `--` | Everything after `--` is passed through to FreeRDP (e.g. `/sound`). |

The session's FreeRDP output is saved under `~/.cache/win-app-linux/` (no secrets at the default log
level). Each log starts with the launcher and FreeRDP versions; include that line when reporting a
problem.

## Troubleshooting

| You see | Meaning | Do |
|---|---|---|
| `TLS certificate FAILED CA/hostname verification` | Gateway cert didn't validate. | Don't bypass. Check the network path (proxy/inspection) and retry. |
| `AADSTS70008 … code … expired` | Sign-in code used too slowly. | Run it again. |
| `AADSTS50206 … not consented` | Per-host consent needed. | It retries automatically; click **Allow**. |
| No window, no error for >1 min (first run after a network change) | Transient gateway stall. | Ctrl-C and run again; the retry usually connects in ~10 s. |
| `sign-in ... waiting for the redirect` times out | Browser didn't reach the blank redirect page. | Finish the sign-in; on the blank page press **Ctrl+L, Ctrl+C**, or paste the URL at the prompt. |
| `E_PROXY_ORCHESTRATION_USER_NOT_AUTHORIZED` | Token came from the wrong tenant, or you aren't assigned to the host pool. | The launcher signs in to the `.rdpw`'s tenant; if it persists, ask your AVD admins about the assignment. |
| `the gateway dropped its connection while you were signing in` | Sign-in (account picker, MFA) outlasted the gateway's idle limit. | It retries once automatically; the second sign-in is quicker. |
| `RDSTLS_RESULT_LOGON_FAILURE` | The session host rejected the username, domain or password. | Give the name in the form the web client accepts, `DOMAIN\name` or `you@company.com`. Don't retry blindly: wrong passwords can lock the account. |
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
  drops that idle connection within a couple of minutes. With FreeRDP up to 3.31 the sign-in URL is
  deterministic, so the script signs in **first** and the code is ready the instant FreeRDP asks.
  FreeRDP **3.32+** adds a random OAuth2 `state` to that URL and rejects a redirect that doesn't
  echo it, so there the script opens the exact URL FreeRDP prints; a warm browser session bounces
  straight through, well inside the window.
- **Consent.** Entra requires a one-time per-session-host consent that FreeRDP can't display; the
  script re-runs that sign-in with the consent page.
- **Flatpak FreeRDP.** The Flathub app already has the PC/SC socket, so the smart card redirects
  from inside the sandbox. The script adds two things at launch: read access to the `.rdpw`'s
  directory (the app only sees `~/Downloads` by default) and the runtime's own `stdbuf`, because a
  host-side `stdbuf` can't reach into the sandbox and FreeRDP's `Browse to:` prompt would sit in a
  buffer. The session host's first-use certificate pin lives under `~/.var/app/com.freerdp.FreeRDP/`.

Upstream, [FreeRDP PR #13329](https://github.com/FreeRDP/FreeRDP/pull/13329) will add
`/gateway:cloud:usgov`; until it lands and ships in your distro, this script bridges the gap.

## Security

- TLS certificate verification is always enforced (OpenSSL chain + hostname); `/cert:ignore` is never
  used. The session host's certificate uses FreeRDP's normal first-use pinning.
- No tokens are written to disk at the default log level. The single-use sign-in codes live only in
  your browser history and expire within minutes.
- `.rdpw` files, `.rdp` files, and logs are git-ignored so they can't be committed by accident.

## Limitations

- **Tested only on Zorin 18 / Ubuntu 24.04**, with both the distro's FreeRDP 3.31 and the Flatpak
  build (3.32.1), against an Azure Government workspace. The RHEL, openSUSE and Arch `--install`
  paths, and releases that depend on the Flatpak fallback (Ubuntu 22.04 and derivatives, Debian 12,
  RHEL 8/9), have not been tested; reports welcome.
- RHEL 8's default `python3` is 3.6; the script needs 3.7+ (`dnf install python3.11`, then run it
  with that).
- The browser CAC module is set up for native Chromium-family browsers; Firefox is not wired up,
  and snap/Flatpak browsers can't be used (see Requirements).
- Host pools without single sign-on — where the web client asks for your password again when you
  open the desktop — have been tested on one pool. The launcher asks for that password and passes
  it to FreeRDP. It also always sets the domain itself, because FreeRDP otherwise pre-fills
  `AzureAD` and appends the domain you give to it (seen in 3.30 and 3.33.1).
- FreeRDP can name the wrong monitors to the window manager when the X server lists them in two
  different orders (seen with a DisplayLink dock), which spread a two-monitor session over all
  four. The launcher watches for this and corrects the window within about half a second of
  entering full screen. It needs `libX11` and `libXinerama`; without them the window is left alone.
- The monitor choice has been tested on one layout (four monitors, 2×2) with the distro's FreeRDP;
  other layouts are covered by the map and numbering tests only.

## License

MIT — see [LICENSE](LICENSE).
