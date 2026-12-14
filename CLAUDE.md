# Project Instructions

<!-- Keep this file lean. Only add things that are NOT inferrable from reading
     the source code: surprising gotchas, easy-to-make mistakes, external facts,
     local workstation details, and behavioral rules for Claude. Everything else
     (host configs, services, modules, flake inputs, etc.) lives in the code. 
     Remember to always update this file when you learn new things! -->

## Gotchas

- **podman load fails on re-load** — `podman load` of an image that already exists errors with `copy_file_range: is a directory`. The launcher handles this automatically (skips load when the same Nix store path is already loaded, `podman rmi` before reload otherwise). If debugging manually, always `podman rmi` first.
- **`CACHIX_AUTH_TOKEN` secret** — CI pushes to the `delirium-systems` cachix cache. The secret must be configured in GitHub repo settings (Settings > Secrets > Actions) for pushes to work. Without it, CI still runs but skips pushing.
- **Launcher args go to the container command**, not to `podman run` flags. `nix run .# -- foo` runs `foo` inside the container (overriding default CMD `/bin/bash`). Exceptions: `--allow-lan`, `--devshell`, `--host-port`, `--port`/`-p`, `--volume`/`-v` are consumed by the launcher. Runtime flags layer on top of declarative config from `extraContainerModules`.
- **Container config is declarative** — Podman run flags (volumes, ports, env, capabilities, dns, etc.) are defined as NixOS-style options in `nix/container-options.nix` and rendered by `nix/render-podman-flags.nix`. Downstream flakes customise via `extraContainerModules` in `lib.mkApp`. List/attr options (volumes, dns, capabilities, securityOpt) **merge** with base values — setting `volumes` in `extraContainerModules` appends to the base mounts, it does not replace them. Use `lib.mkForce` to override base values entirely. Scalar options (network, userns, logDriver) override the base via plain assignment. Runtime CLI flags (`-v`, `-p`) append after declarative ones, so they can override (last `-v` for a given mount point wins).
- **hostPorts is not port publishing**: it only allows outbound TCP from the container to the host.
  The launcher sets the `io.botille.allow-host-tcp` annotation from `hostPorts` or `--host-port`, and a poststart hook adds the ACCEPT rules.
  The separate `ports` option is plain podman `-p` publishing (inbound).
  `--allow-lan` removes the REJECT rules, so `hostPorts` has no effect in that run.
  A host service on `0.0.0.0` is reachable too, but it is also exposed to the LAN, so bind `127.0.0.1`; see the "Network Isolation (OCI Hooks)" section of DESIGN.md for the full mechanism.
- **Run from project directories only** — `$PWD` is bind-mounted read-write at `/work`. Running from `$HOME` or `/` exposes your entire home directory or root filesystem to the AI agent. Always `cd` into a project directory first.
- **Nix store updates are non-destructive** — On image update, new store paths are merged alongside old ones (not wiped). Old paths stay on disk so running containers keep working. The nix DB is reset and reloaded from the new image closure. Run `nix-store --gc` inside the container to reclaim orphaned old paths when no other containers need them.
- **Shell recovery** — If the shell environment breaks after an update, `source /var/nix-store/botille-reload` reconstructs PATH from the current store and the home-manager profile, and re-sources `.bashrc`.
- **Status lifecycle gotchas** — Codex's `SessionStart` also fires after in-turn compaction; do not mark that event idle. Pi 1.x `agent_end` can precede retries or queued continuations; use `agent_settled` for idle. Pi `session_shutdown` runs on reload/session replacement as well as exit, before the next `session_start`.
- **Codex hook metadata** — Codex 0.160 hooks omit effort and session title. Its local SQLite `threads.name` is the displayed/renamed title; `threads.title` can still be the first prompt. `reasoning_effort` is the session value, which can differ from the config default. The metadata fallback uses this private schema best-effort and must never prevent lifecycle reporting.
- **PID 1 is tini**: the image `Entrypoint` in `nix/container.nix` runs the entrypoint script under `tini`, so orphaned processes are reaped.
  Without an init, zombies fill rootless podman's `pids.max` (2048) and every `fork()` in the container fails.
  Do not use podman `--init` instead: it needs catatonit at the host's `init_path`, and `podman run` fails where it is missing.
  Do not switch to catatonit 0.2.1: it leaves SIGTSTP, SIGTTIN and SIGTTOU blocked in the command it starts, which breaks Ctrl-Z in interactive bash.
