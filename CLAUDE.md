# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

NixOS flake for a single VPS (hostname `alfa`, flake output `nixosConfigurations.vps`, x86_64, BIOS/GRUB on
`/dev/sda`). There is no app code and no test suite. "Testing" means the system evaluates and builds.

## Commands

All tools come from the dev shell (`nix develop`, or direnv via `.envrc`): nixfmt, treefmt (nixfmt-tree),
nixos-rebuild, agenix, wireguard-tools, qrencode.

- Format: `treefmt` (pre-commit runs it on `.nix` files).
- Check evaluation: `nix flake check`
- Build without deploying: `nixos-rebuild build --flake .#vps`
- Read one option value: `nix eval .#nixosConfigurations.vps.config.<option.path>`
- Deploy (the user does this; `vps` is an ssh host alias):
  `nixos-rebuild switch --flake .#vps --target-host vps --verbose --sudo`
- Update inputs: `nix flake update`. The nixpkgs channel is pinned in `flake.nix` (`nixos-26.05` now).

## Layout

- `flake.nix`: one `nixosSystem` = `./configuration` + `agenix.nixosModules.default` + an overlay that applies
  `patches/github-runner.patch` to `github-runner` (its "already inside a container" check reads
  `/proc/self/cgroup` instead of `/proc/1/cgroup`). Also the dev shell.
- `configuration/default.nix`: base system (users, sudo, ssh, fail2ban, nix gc, nginx + ACME vhosts, docker,
  the GitHub runner). It imports the service modules `wireguard.nix`, `xray.nix`, `mtprotoproxy.nix`.
- `configuration/hardware-configuration.nix`: made by `nixos-generate-config`. Do not edit.
- `system.stateVersion = "23.11"`: never change it, even when nixpkgs moves forward.
- Website content in `/etc/artslob.me` and `/etc/subd_rk` comes from `builtins.fetchGit` at pinned `rev`s.
  Bump the rev to update a site.

## Public ports (spread across modules)

| Port | Owner | Notes |
|---|---|---|
| 22/tcp | sshd | keys only, fail2ban |
| 80/tcp | nginx | ACME challenges + HTTP→HTTPS redirect |
| 443/tcp | xray (VLESS + XHTTP + Reality) | Reality fallback `dest` is nginx TLS on `127.0.0.1:8444` |
| 8443/tcp | mtprotoproxy | Telegram proxy |
| 51820/udp | WireGuard `wg0` | |
| 53 | dnsmasq | open on `wg0` only, never globally (no open resolver) |

Nginx vhosts listen on `vhostListen` (public :80 + localhost :8444 ssl), not on public :443. When you add a
service, check this table first. Interface names are hard-coded: `ens18` (uplink) and `wg0`.

## Secrets (agenix)

- `secrets.nix` lists each `secrets/*.age` file and the public keys that can decrypt it (the VPS host key +
  personal keys).
- New secret: add an entry in `secrets.nix`, then `agenix -e secrets/<name>.age -i <private key>`, then declare
  `age.secrets.<name>.file = ../secrets/<name>.age;` in the module that uses it (with `owner`/`group`/`mode` if a
  service user reads it).
- After changing recipients in `secrets.nix`: `agenix -r` re-encrypts every secret.
- Secret values must never reach the Nix store. The pattern used by `xray.nix` and `mtprotoproxy.nix`: a
  `writeShellScript` start script reads `config.age.secrets.<name>.path` at runtime and writes the real config
  into the systemd `RuntimeDirectory` (`/run/<service>`, mode 0700). xray fills `PLACEHOLDER_*` values in a
  JSON template with `jq`.
- The user password is `hashedPasswordFile` from agenix (rotate with `mkpasswd -m sha-512`).

## WireGuard peers

Server `10.0.0.1/24` + `fdc9:281f:04d7:9ee9::1/64`. Peer N gets `10.0.0.N/32` + `fdc9:281f:04d7:9ee9::N/128`.
Take the next free N; the device name goes in a comment above the peer. Adding a peer only changes
`configuration/wireguard.nix`. The client config comes from `examples/wireguard/client.conf`. Keys:
`wg genkey`/`wg pubkey` with `umask 077`. QR for phones: `qrencode -r file.conf -o conf.png`.

`clients/` (per-device private keys, `.conf`, QR images) and `wg0.conf` are local and untracked. They hold
private keys: do not read them, print them or commit them.

## Git

- `master` is the default branch. Work happens on a branch named after the nixpkgs release (now `26.05`).
- Commit messages: short, lowercase, imperative (`add ipad to wireguard`, `update lock`).
