---
name: home-server
description: Access Maxime's home machines — maxime-server (maxime@192.168.2.42) and the NixOS homeserver (maxime@192.168.2.43, Nix builder + Attic cache). Use for tasks on either, including building Nix packages/systems on the homeserver; try SSH first, then use the existing maxime-server-nix OpenVPN profile if the network connection fails.
---

# Home Server

- `maxime-server` — `maxime@192.168.2.42` (default target; runs the OpenVPN endpoint and Docker services).
- `homeserver` — `maxime@192.168.2.43` (NixOS host from `~/repos/nixos-dotfiles`; runs the Attic binary cache at `http://192.168.2.43:8085/main` and the nightly `prebuild-desktop` job). Use this one for Nix builds.
- Existing NetworkManager OpenVPN profile: `maxime-server-nix`.
- Use the existing SSH keys, agent and trusted host key; no credentials belong in this skill.

## Establish access

Run the bundled helper before the remote task:

```sh
bash "${CODEX_HOME:-$HOME/.codex}/skills/home-server/scripts/ensure-access.sh" [maxime-server|homeserver]
```

With no argument it targets `maxime-server`. Both hosts are on the home LAN, so the same VPN profile reaches either.

The helper first attempts a noninteractive SSH `hostname` probe with an eight-second connection timeout. If it succeeds, use that connection without changing the VPN. A successful probe means the server is reachable; it may be through the LAN or an already active VPN, so do not claim it proves the user is physically home.

On a network timeout, refusal or unreachable route, it checks the VPN. It activates `maxime-server-nix` only if that profile is inactive, then retries SSH once. An already active VPN is left running. Stop and report the failed step if activation or the retry fails; do not cycle connections, import profiles or change networking settings automatically.

Authentication and host-key failures stop before VPN activation. Resolve the actual SSH error using the existing key/desktop authentication setup; never weaken host-key checking or delete known-host entries to make the probe pass. If a credential prompt is necessary, the user enters it directly in the desktop prompt or terminal, never in chat.

## Work on the server

After the helper succeeds, carry out the user's authorized task through `ssh` to the chosen target. For an interactive shell, use that command directly. Read the target project's instructions before editing or deploying there.

Setting up connectivity does not itself authorize deployments, service restarts or configuration changes. Continue work already authorized by the request without asking again merely to connect. Leave existing connections and unrelated VPN profiles alone; do not disconnect this VPN after the task unless the user asks.

## Build Nix packages on the homeserver

The homeserver builds for the laptop/desktop so their results land in Attic
and the local machine only downloads them. Every desktop host already
substitutes from `http://192.168.2.43:8085/main`, and the server's
`attic-watch-store` user service pushes each new store path to `homeserver:main`
automatically.

1. `ensure-access.sh homeserver`.
2. Sync the flake, keeping `.git` so the remote copy evaluates the same tracked
   (dirty) tree as the local one:
   `ssh maxime@192.168.2.43 'mkdir -p ~/agent-builds' && rsync -a --delete --exclude='/result*' ~/repos/nixos-dotfiles/ maxime@192.168.2.43:agent-builds/nixos-dotfiles/`
3. Build there (long builds: run in the background):
   `ssh maxime@192.168.2.43 'cd ~/agent-builds/nixos-dotfiles && nix build --no-link --print-out-paths .#nixosConfigurations.<host>.config.system.build.toplevel'`
   For a single package use its flake attribute instead.
4. Make sure the result is in the cache before relying on it:
   `ssh maxime@192.168.2.43 'attic push homeserver:main <out-path>'` (a no-op
   if watch-store already uploaded it).
5. Build or switch locally as usual (`nixos-rebuild build --flake .#<host>`, or
   `sudo -A nixos-rebuild switch ...` when the switch is authorized); it
   substitutes from Attic instead of compiling.

Optional check that both sides agree: compare
`nix eval --raw .#nixosConfigurations.<host>.config.system.build.toplevel.drvPath`
locally and on the server; matching paths mean the cached build will be used.

Limits: `maxime` is not a trusted Nix user on the homeserver, so per-build
`--option extra-substituters` is ignored there — anything missing from its
configured caches (Attic, cache.nixos.org) is compiled on the server, which is
the point. Leave `~/agent-builds` on the server; don't commit or push the
flake, start `prebuild-desktop`, or change the server's configuration unless
asked.
