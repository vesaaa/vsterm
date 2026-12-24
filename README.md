# VsTerm

**English** | [简体中文](README.zh-CN.md)

> [!TIP]
> **Year-end offer: lifetime Pro for $2.90** (regular price $29.90) with code **`34RXCOCESR`**.
> Buy on the [website](https://www.vsterm.com/vsbuy?lang=en), or from the purchase screen inside VsTerm, and enter the code at checkout.

<p align="center">
  <img src="assets/branding/logo.png" alt="VsTerm" width="160" height="160">
</p>

<p align="center">
  <strong>Cross-platform SSH terminal manager</strong> (native Rust)
</p>

<p align="center">
  Drawing on the strengths of <strong>WindTerm</strong>, <strong>Termius</strong>, and <strong>FinalShell</strong>:<br>
  professional terminal UX · modern session &amp; credential management · files and ops in one place
</p>

<p align="center">
  <a href="https://www.vsterm.com">https://www.vsterm.com</a>
</p>

<p align="center">
  <a href="https://github.com/vesaaa/vsterm/releases/latest">Download</a> (Windows · macOS · Linux) ·
  <a href="https://apps.apple.com/app/id6844829493?mt=12">Mac App Store</a> ·
  <a href="https://apps.apple.com/app/id6844829493">iPhone &amp; iPad</a>
</p>

<p align="center">
  <sub>The App Store editions (Mac, iPhone, iPad) are not available to Apple Accounts of mainland China or the EU.</sub>
</p>

- GUI: `egui` + `eframe` (`wgpu`: Windows DX12 / macOS Metal / Linux Vulkan)
- Terminal: `alacritty_terminal`
- SSH: built-in `russh` (PTY, remote commands, and SFTP share one authenticated session)
- Config: YAML; credentials: OS keyring + encrypted vault

## Highlights

### Fast under heavy use

Measured with v1.6.0; the full table is under [Performance figures](#performance-figures).

- **Hundreds of small files in seconds**: 600 small files upload or download in about 4 seconds on a connection with 30 ms delay. A project folder or a pile of config files is across before you look away.
- **Long history, little memory**: a terminal keeping 100,000 lines of log needs about 16 MiB for them, and 40 connections with 40,000 lines each need about 111 MiB together. Dozens of servers can stay open all day.
- **A huge log does not freeze the terminal**: `cat` a 1 GB log and memory peaks at about 106 MiB; Ctrl+C stops it within 0.1 seconds.
- **Type while files transfer**: during a large transfer at 10 Mbit/s a key still shows in about 0.3 seconds, and the transfer loses no speed.
- **A thousand servers stay smooth**: with 1,000 saved servers the list draws in under 1 ms a frame, also while searching, and an idle window uses no CPU.
- **One-click container upgrades**: the Containers tab checks the registry for newer images on the SSH host, lets you pick the version, and recreates the container with the same settings and all its data. The old container is kept until the new one runs healthy, and comes back by itself if it does not. Compose services are upgraded the same way.
- **Small native app**: the download is 22 to 31 MB depending on the platform. No Electron, no Java runtime.

### What stands out in v1.3

- **Terminal + files stay in one flow**: shell tabs, bottom SFTP pane, sudo/elevated SFTP, and ZMODEM transfers are integrated into the same SSH workflow.
- **Quick Insert, from the terminal itself**: right-click the session and choose **Quick Insert**. It types a GUID (with or without hyphens), Unix seconds or milliseconds, an ISO 8601 timestamp, today's date (`YYYY-MM-DD`), or an 8-character random string (digits, letters, mixed, or hex) onto the command line.
- **Jump hosts, certificates and find**: reach a server through a saved jump host (like `ssh -J`), log in with OpenSSH certificates, and search the screen and the whole scrollback with ⌘F / Ctrl+Shift+F.
- **Saved paths**: the star in front of the path keeps the folders you use often, for one server or for all of them. One click goes there.
- **New files from the SFTP pane**: right-click the empty area of the file list and choose **New file**. `.sh` starts with `#!/bin/sh` or `#!/bin/bash`; `.json`, `.config`, `.yaml`, and `.txt` start empty. The file is written to the host immediately, and the name is selected so you can rename it in place.
- **Desk pets**: Monkey, Golden Buddha, Taishang Laojun, Cloud Bun, and Ops Zombie are Pro (14-day trial). Dog, qi fighter, jade loong, and the excavator are free. Pictures below.
- **Ops panels are first-class, not side utilities**: routes, connections, path trace, IP quality, system info, and live host metrics are built into the app.
- **Docker / Podman without leaving the session**: a Containers tab lists containers and images on the SSH host or this computer, with start / stop, logs, exec, update checks, safe upgrades with rollback, port forwarding to this computer, and disk cleanup.
- **Every process on the server**: a Processes tab (Linux and macOS hosts) lists processes as a sortable list or a parent/child tree, and shows for each one its executable, full command line, working directory, what started it (systemd service, container, SSH login, cron…), its ports and connections, disk I/O and, on request, its environment, with end / force-kill and systemd restart / stop / logs.
- **Java diagnostics, containers included**: for a JVM on the host or in a Docker / Podman container, see heap and GC live, find the thread burning CPU and its stack, spot deadlocks, take a class histogram or a heap dump to download, or start Arthas in one click — even on servers without internet.
- **Disk analysis and management**: find what fills a disk (directories, large files, deleted files still held open) and clean it up safely; see disks, partitions, LVM and SMART health, initialise new disks, grow after a cloud resize, test disk speed, manage swap, check fstab, and mount NFS / SMB / object storage or connect iSCSI.
- **Security audit**: a read-only check for intrusion signs, risky SSH settings and brute-force attempts, accounts, exposed databases, the firewall, pending security updates and file permissions, each with its fix command; one-click fixes (Pro) roll back on their own unless kept.
- **Your AI tools can work on your servers, as far as you let them**: Claude Code, Codex and other MCP tools can look at a server's status, run commands and move files through VsTerm. Every server is off until you open it (all at once, by folder or one by one), either with a confirmation for each command or for the AI to act by itself. Passwords and keys never reach the AI, and everything it did is on record. See [AI access](#ai-access).
- **Progress is visible**: both **SFTP** and **ZMODEM (`rz` / `sz`)** transfers expose progress / queue state instead of disappearing into a blocking dialog or a blind background task.
- **Topology and line-quality tooling is richer than a plain terminal**: router-aware topology (OpenWrt, Asuswrt-Merlin, Linux) with proxy / VPN links, DHCP clients and policy routes, per-hop geo/ASN enrichment, fraud / datacenter / blacklist checks, and connection charts are available without leaving the session.
- **Native desktop app**: no Electron; Rust + `wgpu`, with software-render fallback for VM / RDP-style environments.

### Screenshots

#### Terminal workspace

<img src="assets/screenshots/overview_terminal.webp" alt="VsTerm terminal overview with session tree, terminal, and bottom pane" />

#### Route Info: network topology with proxy / VPN links

<img src="assets/screenshots/routes_diagram.webp" alt="VsTerm Route Info topology of an OpenWrt router with sing-box and WireGuard links" />

#### IP quality check

<img src="assets/screenshots/ip_quality.webp" alt="VsTerm IP quality panel with risk, org, location, and blacklist results" />

#### Path trace with geo / ASN enrichment

<img src="assets/screenshots/path_trace_geo.webp" alt="VsTerm route trace with latency bars, loss, ASN, location and coordinates" />

### Feature comparison across mainstream SSH terminal tools

Legend: `✅` built in and surfaced as a first-class workflow, `◐` supported in a narrower / companion-tool / plugin-style way, `✗` not a headline built-in capability in the usual product workflow.

| Capability | VsTerm | WindTerm | Termius | FinalShell | MobaXterm | SecureCRT | Xshell | Tabby |
|------------|--------|----------|---------|------------|-----------|-----------|--------|-------|
| Implementation language | Rust | C/C++ | Electron | Java | C++ | C++ | C++ | Electron |
| Max terminal scrollback lines | 100k / 500k (Pro) | unlimited | - | - | 360,000 | 128,000 | ~2.1B | 25,000 |
| Command-block folding / outline in terminal output | ✅ | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Integrated SFTP pane / remote file manager | ✅ | ✅ | ✅ | ✅ | ✅ | ◐ | ◐ | ◐ |
| SFTP transfer progress / queue visibility | ✅ | ◐ | ◐ | ✅ | ◐ | ◐ | ◐ | ◐ |
| ZMODEM (`rz` / `sz`) built in | ✅ | ✅ | ✗ | ✅ | ◐ | ✅ | ✅ | ✅ |
| ZMODEM progress surfaced in the app | ✅ | ✅ | ✗ | ◐ | ◐ | ◐ | ◐ | ◐ |
| Terminal ↔ file-pane path sync | ✅ | ✗ | ◐ | ◐ | ✗ | ✗ | ✗ | ✗ |
| Elevated SFTP that can follow `sudo -i` / `su` | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Route diagram / policy-routing topology | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Path trace with geo / ASN enrichment | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Built-in IP quality / reputation checks | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| CPU / memory / storage graphical monitor | ✅ | ◐ | ✗ | ✅ | ✗ | ✗ | ✗ | ✗ |
| Connection / socket monitoring panel | ✅ | ✗ | ✗ | ◐ | ✗ | ✗ | ✗ | ✗ |
| Connect effects / motion polish | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Desk pet | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| SSH via SOCKS5 / HTTP CONNECT proxy | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Notes:

- The table is intentionally strict: it favors **built-in, documented, end-user-visible workflows** over “possible via shell commands” or “can be scripted externally”.
- Some commercial tools split file-transfer UX into a companion app or a separate tab, which is why several cells are `◐` instead of `✅`.
- Scrollback figures use publicly documented defaults / maxima where available (`-` = not clearly documented). VsTerm grows dynamically: **100,000** lines on Standard, **500,000** on Pro.

### Performance figures

Measured with v1.6.0.

| Scenario | VsTerm |
|----------|--------|
| A terminal keeping 100,000 lines of log history | about 16 MiB of memory |
| 40 server connections, each keeping 40,000 lines of history | about 111 MiB for all the history |
| `cat` of a 1 GB log | about 106 MiB of memory at the peak; stops within 0.1 s of Ctrl+C |
| Transferring 600 small files (connection with 30 ms delay) | about 4 seconds, upload or download |
| Typing while a large file is transferred at 10 Mbit/s | a key shows in about 0.3 seconds; the transfer is as fast as without typing |
| 1,000 saved servers | under 1 ms per frame, 0% CPU when idle |
| Resizing a window with 100,000 lines of history | under 1 ms per step |
| Connection lost during a transfer | reported at once; continues where it stopped after reconnecting |

### Standard vs Pro

VsTerm runs fully offline for SSH work. **Personal Cloud** (account login, entitlement, and encrypted sync) is optional. **Pro** unlocks after a binding-checked cloud entitlement (e.g. GitHub Star promo or redeem). Every install also gets a **14-day trial** of the local Pro features: the 500,000-line scrollback, the Pro setup tools below, and the Monkey, Golden Buddha, Taishang Laojun, Cloud Bun, and Ops Zombie pets. Cloud sync is not part of the trial.

| Capability | Standard | Pro |
|------------|----------|-----|
| Local SSH sessions, SFTP, ZMODEM, ops panels | ✅ | ✅ |
| Encrypted local credential vault | ✅ | ✅ |
| Max terminal scrollback | 100,000 lines | 500,000 lines |
| Processes, Disk analysis and cleanup, disk devices / SMART / fstab check, speed test, swap, initialise and grow disks, Java process overview and thread CPU | ✅ | ✅ |
| Add NFS / SMB / object storage mounts, connect iSCSI targets, add a disk to an LVM volume group | 14-day trial | ✅ |
| Java class histogram, heap dump, one-click Arthas | 14-day trial | ✅ |
| Security audit, with fix commands to copy or run in the terminal | ✅ | ✅ |
| One-click security fixes (harden SSH, enable ufw, fix permissions) | 14-day trial | ✅ |
| View, remount, unmount, remove and disconnect existing network storage | ✅ | ✅ |
| Desk pet — dog, qi fighter, excavator, jade loong | ✅ | ✅ |
| Desk pet — monkey, Golden Buddha, Taishang Laojun, Cloud Bun, Ops Zombie | 14-day trial | ✅ |
| Personal Cloud account / devices | ✅ | ✅ |
| Cloud sync (sessions, commands, layouts, preferences, credentials) | ✗ | ✅ |
| Future enhancements | Not supported | Continuously supported |

**Buy Pro:** sign in under **Preferences → Account**, then use the purchase action (it opens the buy page in your browser). You can also go directly to [https://www.vsterm.com/vsbuy](https://www.vsterm.com/vsbuy).

#### Cloud sync &amp; data security

Uploads are **client-side encrypted**. The server stores ciphertext only and cannot read your sessions, commands, layouts, preferences, or vault contents.

| Layer | Algorithm / model |
|-------|-------------------|
| Device identity (local key pair) | **Ed25519** — private key stays in the OS keyring; never uploaded |
| Sync object encryption | **AES-256-GCM**, key derived from your **master password** (Argon2id → VSC2 blob) |
| Credential vault inside sync | Already encrypted locally; sync wraps the sealed `vault.enc`, not plaintext passwords |

Without your master password (and the derived sync key), cloud blobs are not decryptable — including by VsTerm operators.

### Desk pets &amp; connect effects — ops with a pulse

- **Desk pets** (Options → Effects → Desk Pet). Drag anywhere in the window.

<table>
<tr>
<td colspan="5"><strong>Pro</strong> · 14-day trial</td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/desk_pet_monkey.webp" width="200" alt="Monkey"><br>Monkey</td>
<td align="center"><img src="assets/screenshots/desk_pet_buddha.webp" width="200" alt="Golden Buddha"><br>Golden Buddha</td>
<td align="center"><img src="assets/screenshots/desk_pet_laojun.webp" width="200" alt="Taishang Laojun"><br>Taishang Laojun</td>
<td align="center"><img src="assets/screenshots/desk_pet_cloud.webp" width="200" alt="Cloud Bun"><br>Cloud Bun</td>
<td align="center"><img src="assets/screenshots/desk_pet_zombie.webp" width="200" alt="Ops Zombie"><br>Ops Zombie</td>
</tr>
<tr>
<td colspan="5"><strong>Free</strong></td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/desk_pet_dog.webp" width="200" alt="Dog"><br>Dog</td>
<td align="center"><img src="assets/screenshots/desk_pet_fighter.webp" width="200" alt="Qi fighter"><br>Qi fighter</td>
<td align="center"><img src="assets/screenshots/desk_pet_dragon.webp" width="200" alt="Jade loong"><br>Jade loong</td>
</tr>
</table>

The excavator is free too.
- **Connect effects**: trail inhale / shatter rebuild; tab accent sweep after connect
- Falls back to a lower frame cadence when no hardware GPU is available (e.g. some RDP / WARP setups)

## First run

Download a build from [Releases](https://github.com/vesaaa/vsterm/releases), unpack, and run. On a Mac you can also install from the [Mac App Store](https://apps.apple.com/app/id6844829493?mt=12); for iPhone and iPad see [below](#iphone-and-ipad). The first launch creates `~/.vsterm/` (including a demo session tree).

To bring over a host list: **File → Import from Others**, then **WindTerm** (`.wind` / `profiles/`), **Xshell** (`Sessions` / `.xsh`), **FinalShell** (data dir or `conn/`), **MobaXterm** (`MobaXterm.ini` / `.mxtsessions`), **Tabby** (`config.yaml`), **OpenSSH** (`~/.ssh/config`), or **SecureCRT** (`Sessions` / `.ini`). SSH hosts and groups come across (two folder levels). Encrypted passwords are not copied — you enter them on first connect. A private-key *file path* keeps public-key auth; named keys stored inside Xshell / FinalShell are not resolved.

The macOS builds are signed and notarized by Apple (since 1.5.10) and open directly. The Windows build is not signed yet — Windows may warn once; use the steps below.

### Windows (SmartScreen)

1. Unpack and double-click `VsTerm.exe`
2. If Windows protects your PC, open **More info**
3. Choose **Run anyway**

Or: right-click `VsTerm.exe` → **Properties** → check **Unblock** → OK, then open again.

### macOS

1. Download the matching chip DMG: Apple Silicon `vsterm-macos-arm64.dmg`, Intel `vsterm-macos-x64.dmg`
2. Open the DMG and drag **VsTerm** into **Applications** (runtime data such as GeoIP is inside the `.app` — no separate `tools/` folder)

Upgrading from 1.5.9 or earlier: macOS asks once more for access to the saved passwords in Keychain, because the signing certificate changed.

### Mac App Store

VsTerm is also on the [Mac App Store](https://apps.apple.com/app/id6844829493?mt=12) (not available to Apple Accounts of mainland China or the EU). macOS installs and updates it. Compared with the DMG:

- No local shell — the store edition runs in Apple's sandbox. Everything else is the same.
- Pro is a one-time purchase through Apple. Discount codes from the website do not apply there.
- Sign in with your VsTerm account to use that purchase on your other devices.

### iPhone and iPad

VsTerm for iPhone and iPad is on the [App Store](https://apps.apple.com/app/id6844829493) (iOS / iPadOS 17 or later): a native app on the same SSH core as the desktop.

> [!NOTE]
> The App Store does not offer VsTerm to Apple Accounts of **mainland China** or of **EU countries**. With such an account the link above shows "not available in your country or region". An Apple Account of another region is needed to install it.

- A terminal made for the phone: a key bar with Esc, Ctrl, Tab and arrows, and command suggestions above the keyboard.
- Live CPU, memory, disk and network; processes; network connections.
- Docker / Podman containers: start, stop, restart, logs, one-tap upgrade.
- Files: browse, preview, edit, upload and download.
- Jump hosts and SOCKS5 / HTTP proxies.
- Free. Pro is a one-time purchase through Apple that adds cloud sync with VsTerm on your computers; Pro bought in the Mac App Store edition with the same Apple Account works here too.

More: <https://www.vsterm.com/ios.html>

### Linux

```bash
chmod +x VsTerm
./VsTerm
```

## AI access

VsTerm can lend saved servers to an AI tool on the same computer (Windows, macOS from the website, Linux; not the Mac App Store edition).

1. Options → Preferences → **AI access**: switch it on.
2. Copy the setup line for your tool (Claude Code, Codex, or JSON for others) and restart the tool.
3. Choose what the AI may do on all servers:
   - **Off** (default): the AI does not see the server.
   - **Ask me**: status, processes, containers and connections are read directly; each command and file is confirmed in VsTerm, which opens by itself when needed.
   - **Direct**: the AI acts without asking, and VsTerm need not be open. It has all the rights of the server's login user; with a root login that is the whole server.
4. For exceptions, right-click a folder or a server in the list and pick **AI access**, or use the server's edit dialog. The smaller scope wins: a server's own setting, then its folder's, then the one for all servers. The settings page lists every exception.

Good to know:

- Command output and file contents go to the AI service you use.
- "Direct" is for the servers that are there when you choose it. A server that is added, moved in or given another address later asks first, until you include it on the settings page.
- Files on this computer outside the folder the AI works in are always confirmed.
- When a server's password is not saved, or it was never connected to from this computer, VsTerm comes to the front and asks you to log in or to check its host key. What you type stays in VsTerm, and the connection is kept until it has been idle for 5 minutes. For work while you are away, save the password and connect once first.
- Without an AI tool: `vsterm-cli run <server> -- <command>`; `vsterm-cli --help` lists the rest. On macOS it is `/Applications/VsTerm.app/Contents/MacOS/VsTerm --cli`.

## Font licenses

Embedded fonts are SIL OFL 1.1; see `assets/fonts/`.

## License &amp; copyright

Official builds of VsTerm — Free and Pro — may be used **free of charge for personal and commercial purposes**, including at work and in production. The license restricts decompiling, cracking, tampering and redistribution; the source code is **All Rights Reserved**. Full terms: [`LICENSE`](LICENSE).

**Copyright holder:** vesaa

| Use | Allowed? |
|-----|----------|
| Personal or commercial use of official builds (Free / Pro), incl. company production | Yes |
| Pro on several of your own devices; sharing a Pro account | Yes |
| Distributing unmodified official installers inside your organisation | Yes |
| Public download mirrors | Only with written permission |
| Decompiling, reverse engineering, cracking license / trial / Pro checks | No |
| Modifying, repackaging or rebranding builds; selling them | No |
| Publishing, forking or embedding the source code | No |
| Good-faith security research, reported privately | Yes |

**Pro, volume licensing and security reports:** [vesaazheng@gmail.com](mailto:vesaazheng@gmail.com)

> Third-party libraries and embedded fonts remain under their own licenses.
