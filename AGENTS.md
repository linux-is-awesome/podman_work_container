# Agent Instructions

Read this file before changing the project. Priority: current user instruction > this file > defaults. If they conflict, follow the user and update this file when the decision should persist.

## Sense-check

- Users may make unclear, contradictory, or poorly framed requests. That is expected.
- Before non-trivial implementation, judge whether the request makes sense for this repo.
- If something is bad design, over-engineered, fragile, or conflicts with these instructions: say so clearly, explain why, and **do not implement** until the user explicitly approves a direction.
- Answering a design question or asking whether something is possible is not approval to build.

## Consistency

- **No backward compatibility** unless the user asks in this session (no migration shims, dual paths, or old-name cleanup).
- Keep project `src/host/{run,service-start,service-status}` aligned with installed `/usr/local/lib/work_container/src`.
- Layout: `src/host/` (install/runtime, `app-runners/`, `wrappers/`, `desktop/`, `host-open/`), `src/container/` (image entrypoint; `COPY`’d), `src/dev/` (build/configure; project-only).
- Config pattern: templates under `config/{vpn,proxy,shell,agent,xdg,routing,ssh}/` → runtime under `/etc/...` in the container (same as VPN), except `routing/` seeds APP_HOME `~/.config/`, `ssh/` seeds APP_HOME `~/.ssh/config`, and `agent/opencode/` seeds APP_HOME `~/.config/opencode/AGENTS.md` (pointing to `~/AGENTS.md`) when missing. Passwd/group: mount a merge of `/etc` + `/usr/lib` when altfiles exist (Atomic stubs); otherwise `/etc` as-is — keeps `nobody`/`nogroup` for tinyproxy.
- Status = real runtime (socket/process/log), not configured-only. Logs: plain text, no custom bracket prefixes.
- Say **image** (not archive). No new runtime deps unless requested.
- Consistency changes: update code and this file in the same task.
- **Apps in the image:** prefer current/upstream installs (apt, rolling release URLs, `@latest`) over pinning a specific version in the Containerfile unless the user asks or a documented constraint requires it (e.g. strongSwan package names).

## Shape

- `./setup` → `src/host/` or `src/dev/`. Container/service name: `work_container`.
- Install flattens host runtime into `/usr/local/lib/work_container/src` (+ `config/`); wrappers → `/usr/local/bin`.
- `resolve-paths`: project = `src/host/../../`; installed = `…/work_container` (sibling `config/`).
- Container APP_HOME: `~/.containers/work_container/home` (`HOME`/`XDG_*`/`BROWSER`/`WORK_CONTAINER_HOST_HOME` set in `service-start`). Host home bind-mounted at its real path and, when that is not `/home/<user>` (e.g. Silverblue `/var/home/<user>`), also at `/home/<user>` so FHS paths work; service cwd = host home.
- `exec-in` / `work-container-app` / `sf`: `--workdir "${PWD}"` (must exist in container). `work-shell`: same, else fall back to container `HOME`.
- `config/agent/`: in-container `AGENTS.md` (including temp-file rules); install seeds APP_HOME `~/AGENTS.md`, and seeds OpenCode rules `config/agent/opencode/AGENTS.md` → APP_HOME `~/.config/opencode/AGENTS.md` when missing (referencing `~/AGENTS.md`).

## VPN / network / proxy

- Kill-switch (`entrypoint`): IPv4 default DROP; internet only via IPsec policy; IKE UDP to `VPN_SERVER_IP`; TCP to bridge GW for host-only backends; tinyproxy INPUT on `NODE_PROXY_PORT`; IPv6 all DROP; `TCPMSS --clamp-mss-to-pmtu` on IPsec OUTPUT. Tests: `tests/verify-killswitch-features.sh`.
- IPv4-only (`gai.conf`, `disable_ipv6`). Bridge MTU 1400; charon MSS 1360; child `copy_df`. DNS from gateway via `vpn-updown` (`PLUTO_DNS4_*`) — no hardcoded resolvers.
- Host UFW: when active (Omarchy), `host-ufw` sets `DEFAULT_FORWARD_POLICY=ACCEPT` (bridge DNS/IKE) and `ufw allow in on podman0` so container → `host.containers.internal` (SSH/host-shell, ngrok, host dev ports) is not dropped by `DEFAULT_INPUT_POLICY=DROP`. Uninstall removes the podman0 INPUT rule. Forward-only after.rules hooks do **not** fix `IN=podman0` INPUT drops.
- Host SSH for `host-shell`: `ensure-host-deps` requires OpenSSH server and enables `sshd`/`ssh`; `host-shell` auto-generates `~/.ssh/id_ed25519` on the host home if missing and authorizes it. Do not open WAN SSH in UFW — only the podman0 INPUT allow.
- Watchdog: retry while down; do not exit the container if VPN is initially down. DPD: `dpd_delay=10s`, child `dpd_action=restart`. “Public egress IP” log = connectivity check only.
- Proxy: `config/proxy/`; render to `/etc/tinyproxy/tinyproxy.conf`. `service-start`/`service-status` report listen-socket reality.

## GUI / host bridges

- Desktop: `src/host/desktop/apps/` → `~/.local/share/applications`; bundled app SVGs → `/usr/local/share/icons/hicolor/scalable/apps` (themeable `Icon=` names; not `~/.local` hicolor — a partial user hicolor shadows Adwaita’s fallback and breaks chevrons). Install copies system `hicolor/index.theme` into `/usr/local/share/icons/hicolor` when missing. Launch via `work-container-app` (no per-app host wrappers).
- App-runners (host-owned, bind-mounted into container): must `exec` the real Electron/Chrome binary, not the mount path (`chrome` → `/opt/google/chrome/chrome`, `code` → `/usr/share/code/code`, `desktop-plus` → `/usr/lib/desktop-plus/desktop-plus`). `BROWSER=/usr/local/bin/chrome-work-open`. Alternate VS Code: `vscode-work-alt` → `/usr/local/bin/code-alt` (APP_HOME `code-alt-app` tree = mostly symlinks to stock `/usr/share/code` + `Code-Alt` profile; `vscode-work-alt.desktop` / `code-alt` icon / `StartupWMClass=vscode-work-alt`). Copies Electron + `out/main.js`/`mainImpl.js` + `resources/app/extensions` (symlink realpath would load stock paths and break auth extensions / wmclass) and sets `linuxDesktopName=vscode-work-alt`; `host-mounts` binds `app-runners/vscode-work-alt.desktop` → `/usr/share/applications/vscode-work-alt.desktop` so VS Code `setDesktopName` runs — separate wmclass/taskbar from stock `code`. Uninstall removes rebuildable `code-alt-app` only; keeps `Code-Alt` profile/extensions.
- GUI session: Wayland + `DBUS_SESSION_BUS_ADDRESS` via `podman_append_gui_session_env` (re-resolves a live `wayland-*` on each app exec). Timezone: `TZ` + zoneinfo file mount (not symlink `/etc/localtime` alone).
- SSH/git: private keys stay in APP_HOME `~/.ssh`. Forward host `SSH_AUTH_SOCK` (`gcr/ssh`, keyring/`openssh_agent`/…) on `podman run` when present and on every `work_container_exec_as_user` so unlocked keys cache in the host agent for the desktop session. Seed `AddKeysToAgent yes` via `config/ssh/config` when APP_HOME `~/.ssh/config` is missing. No host agent → passphrase prompt every time (git still works).
- Chrome Wayland screen share: host portal + PipeWire sockets (via `XDG_RUNTIME_DIR`); image needs PipeWire **client** stack (`libpipewire-0.3-0`, `libpipewire-0.3-modules`, `pipewire` for `client.conf`) — no PipeWire server in the container.
- `service-start`: bind-mount `/run/user:/run/user:rslave` (not `/run/user/<uid>`) so logout/login recreating the uid runtime dir does not orphan Wayland/DBus/Pulse mounts; `XDG_RUNTIME_DIR` still `/run/user/<uid>`. Infer `WAYLAND_DISPLAY` from the first live `wayland-0`…`wayland-32` socket (Hyprland uses `wayland-1+`; GNOME typically `wayland-0`), and `DISPLAY`/`XAUTHORITY` from `/tmp/.X11-unix` + mutter auth when present.
- `WAIT_FOR_GUI=1` (systemd install): short wait for any Wayland socket (default 30s); GPU/Pulse optional — continue headless if missing. `TimeoutStartSec` must stay above GUI+payload budgets so systemd does not kill the oneshot mid-wait.
- Devices: `--privileged`, `/dev:/dev:rslave`, `/run/udev:ro` when present, optional `pcscd` rundir.
- Host-open (`src/host/host-open/`): `bin/*` → PATH bridges into the container; optional `apps/*.desktop`, `bind-paths.list`, `config/xdg/mimeapps.list` — mounted generically by `host-mounts`. `xdg-open` wrapper (`bind-paths` → `/usr/bin/xdg-open`) sends **regular files** to `host-xdg-open` (host transient unit: source `host-session-env`, then `systemd-run --user bash -lc xdg-open …`; no SSH); directories use `inode/directory` → `host-file-manager.desktop` → same `host-xdg-open`; Debian `xdg-open` copied in image to `/usr/local/lib/work-container/xdg-open` (same name; wrapper bind is on `/usr/bin/xdg-open`). http(s) and other URI schemes (`mailto:`, `tel:`, …) stay on stock container `xdg-open` (VPN Chrome / in-container handlers). No http(s) in `mimeapps.list`. `host-shell` = SSH to `host.containers.internal` (passwd home keys, not APP_HOME); after SSH sources installed `host-session-env` (GUI/Wayland/DBus/`XDG_*` only). mise-export PATH is **not** in `host-session-env`: `host-toolchain-env` prepends APP_HOME `~/.local/share/host-toolchain/bin`; install inserts a marked hook in the host `~/.bashrc` above the interactive `return` (same area as other tool PATH). Native terminal and host-shell share that one file; `host-shell -c` uses `bash -lc` (this host’s `~/.profile` sources `~/.bashrc`). `mise-export <name>` (inside the container) registers shims → `host-toolchain/run`; `--remove` / `--list`. `host-shell -c '…'` → `systemd-run --user --pipe -p KillMode=process` + `bash -lc`. `work-editor-open` = Desktop Plus **Custom Editor** router (running IDE incl. `code-alt` / `Code-Alt` → APP_HOME `~/.config/work-editor-routing.conf` `[code]`/`[code-alt]` → default stock VS Code); template `config/routing/work-editor-routing.conf` seeded if missing; launches via `/usr/bin/code` and `/usr/local/bin/code-alt` runners. Normalizes Silverblue dual-home paths (`/var/home/<user>` → `/home/<user>`) before route/running-IDE matching.
- Fonts: mount host fontconfig/font dirs. Entrypoint runs `fc-cache -f` so bind-mounted host fonts (and APP_HOME `~/.cache/fontconfig` after migration) are rescanned — Atomic/composefs mtimes otherwise leave a stale empty cache. Do **not** mount host GTK `settings.ini`; generate via `host-gtk-settings` (gsettings, else copy) → `/etc/gtk-3.0|4.0/settings.ini`.

## Image / tools

- Base image: `debian:trixie-slim` (pin `strongswan-charon` + `strongswan-starter` so entrypoint keeps `ipsec`; trixie’s `strongswan` metapackage otherwise prefers `charon-systemd`).
- `./setup build` uses layer cache (fast Containerfile/config tests). `./setup build-fresh` runs `podman builder prune -af` then `build --no-cache` (fresh Chrome/Code/Desktop Plus/`sf`/…). Desktop Plus from apt.desktop-plus.org. Extra CLIs (e.g. OpenCode) → mise in APP_HOME, not baked into the image.
- `mise`/`pipx` + agent CLIs (`rg`, `fd`, `jq`, …) in image; LibreOffice headless (`libreoffice-calc-nogui`, `libreoffice-writer-nogui`, `fonts-liberation`, `python3-uno` → `soffice` + UNO) for agent sheet recalc / office→PDF. User runtimes persist in APP_HOME. No compilers / extra tool repos in image by default.
- SF auth storm watch (`sfdx-auth-watch`): if ≥20 writes to one `~/.sfdx` org auth JSON in 30s, kill VS Code extension hosts; 60s cooldown. Tunables `SFDX_AUTH_STORM_*`.

## Touch often

`setup`, `src/host/{install,uninstall,ensure-host-deps,service-*,run,exec-in,host-mounts,host-ufw,host-sshd,host-podman-exec,host-gtk-settings,host-session-env,host-toolchain-env,host-toolchain,app-runners,wrappers,host-open,desktop}`, `src/container/{entrypoint,vpn-updown,sfdx-auth-watch}`, `src/dev/{build,build-fresh,configure-vpn}`, `config/{vpn,proxy,shell,agent,xdg,routing,ssh}/`.
