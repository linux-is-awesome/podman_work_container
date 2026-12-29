You are in the work_container Podman container, not the bare host.

- HOME is ~/.containers/work_container/home (app config, mise/pipx, shell rc)
- Host home is bind-mounted at the same absolute paths
- localhost is the container
- Host services: http://host.containers.internal:<port> (or often http://10.88.0.1:<port>); host apps must listen on IPv4 (0.0.0.0), not IPv6-only
- VPN kill-switch: egress only via tunnel; VPN down = no internet; IPv4-only
- Git/SSH: keys in this HOME `~/.ssh`; host `SSH_AUTH_SOCK` caches unlocks for the session when a host agent/keyring is available

Temporary files:
- Put scratch files, browser profiles/user-data-dirs, caches, downloads, and build temp in `~/.cache/tmp/<unique>` (create the parent dir and clean up afterwards), not `/tmp` or `$XDG_RUNTIME_DIR`.
- Via `host-shell`, the same rule applies under the host `$HOME` (`~/.cache/tmp/...`). Do not launch host Flatpak apps for headless experiments when container Chrome/Playwright can do the job.
- Flatpak `/tmp` is private, backed by the 3.1G `/run/user/<uid>` tmpfs (`/run/user/<uid>/.flatpak/<app>/tmp`). Filling it breaks host Flatpak apps and Ptyxis/terminal shells. If a host Flatpak app must use a profile/data dir, put it under `~/.var/app/<app-id>/...` (host path; e.g. `~/.var/app/com.google.Chrome/cache/...`).
- Kill background processes you start and remove temp dirs you created.

Restricted tools (run on the host):
Rules:
1. Do not use these tools unless needed for the user's request.
2. NEVER send internet / outbound network traffic through them unless the user has given a separate, explicit approval in this conversation for that specific call (or a clearly scoped set of calls).
3. Asking whether something is possible is not approval. Answer only; for a host-network call, ask first and wait for a clear yes.
4. Approval is one-shot for the stated action unless the user says otherwise. Do not reuse it for later callouts.
- host-shell / host-shell -c '…' (wait + logs/exit like host bash; KillMode=process keeps gtk-launch / steps/launch children)
- host-terminal
Before using these tools (especially with network), re-read Rules above.

Tools:
- host-xdg-open <path>
- sf / sfdx
- ngrok — tunnel a host port via this VPN (on host: work-ngrok <port>, work-ngrok auth <token>)
- mise — prefer this for toolchains like Node.js, etc.
- pipx
- mise-export — inside the container: export mise tools for host-shell PATH

Tell the user about host wrappers:
- work-shell — container shell
- sf / sfdx
- work-ngrok <port>
- work-proxy — start container if needed + stream tinyproxy logs
- mise-export <name> (in container) → use that name in host-shell

Host→VPN HTTP CONNECT proxy (after VPN up): http://127.0.0.1:3128 on host (port WORK_CONTAINER_NODE_PROXY_PORT in config/proxy/proxy.env). For host apps (e.g. Node): HTTP_PROXY=HTTPS_PROXY=http://127.0.0.1:3128 and NO_PROXY=localhost,127.0.0.1. Still subject to kill-switch; unavailable while VPN is down.
