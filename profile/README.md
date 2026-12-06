<p align="center">
  <img src="https://raw.githubusercontent.com/kestrel-distro/.github/refs/heads/main/profile/kestrel-mark-512.png" alt="Kestrel" width="160">
</p>

<h1 align="center">Kestrel</h1>

<p align="center">
  A standalone Linux distribution built on Arch, with one shaped desktop and a
  kernel that carries a scheduling bridge for it.
</p>

<p align="center">
  <a href="https://github.com/kestrel-distro/iso/releases/latest">Download</a> ·
  <a href="https://github.com/kestrel-distro/kestrel">Payload</a> ·
  <a href="https://github.com/kestrel-distro/docs">Documentation</a> ·
  <a href="https://github.com/kestrel-distro/kestrel/tree/main/manual">Manual</a>
</p>

## What Kestrel is

Kestrel is its own Linux distribution. It starts from Arch, then replaces the
parts that decide how a desktop feels instead of layering configuration on top
of a generic system:

- **Hyprland + Quickshell, built as one set.** Kestrel ships its own Hyprland
  and Quickshell source packages, plus the rebuilt shared-library closure
  (`aquamarine`, `hyprutils`, `hyprlang`, `hyprgraphics`, `hyprcursor`,
  `hyprwire`, and an explicit-sync `qt6-base`) compiled with the same
  `x86-64-v3`/ThinLTO flags.
- **foot is the terminal.** The Kestrel fork sets the per-task hint in the
  terminal, its render threads and the processes it spawns, runs one shared
  `foot --server` in the `kestrel-term` slice, and launches every window through
  `kestrel-footclient` so the palette follows the theme. Terminals run fish;
  internal scripts stay bash.
- **A kernel built for the desktop.** `linux-kestrel` is the kernel the live
  image boots and installs: Clang ThinLTO, `x86-64-v3`, full preemption, 1000 Hz,
  sched_ext, DAMON reclaim and NTSYNC, from the CachyOS-class recipe. Currently
  7.2.10.
- **A scheduling bridge, not just a scheduler.** The kernel exposes a per-task
  hint (`sched_setattr(2)`, flag `1ULL << 40`, value `0..1024`).
  `libkestrel-hint` sets and reads it, `kestrel-broker` places processes in
  resource-class cgroups, and `scx_kestrel` consumes the hint through
  `scx_bpf_task_hint()`.
- **Installed by copy.** The live ISO boots a complete Kestrel desktop and the
  installer copies that root filesystem to disk, the casper/anaconda model.
  There is no second definition of the system and no repository contacted during
  the install.

## How the pieces fit

```
Hyprland / Quickshell / foot / apps
        │  libkestrel-hint (sched_setattr hint)
        ▼
kestrel-broker ── cgroups (desktop, term, browser, background)
        │
        ▼
linux-kestrel ── per-task hint in sched_ext
        │
        ▼
scx_kestrel (scx_layered fork, baked layer set)  ← scx_loader / scxctl
```

`scx_kestrel` is the default scheduler of the session; `scx_bpfland` stays
installed as the fallback and is what `kestrel-bench` measures against.

## Try it

Grab the latest image from
[`iso` releases](https://github.com/kestrel-distro/iso/releases/latest) — the ISO
is published as split parts with an `ASSEMBLY.txt` and a `SHA256SUMS.parts`:

```bash
cat kestrel-*.iso.0*.part > kestrel.iso
sha256sum -c kestrel.iso.sha256
kestrel-iso-flash kestrel.iso        # from a kestrel-distro/iso checkout
```

Boot it, then pick **Install Kestrel** from the Super+D menu. Encryption is the
default; the same wizard installs unencrypted, into free space alongside another
OS, or defers account setup to first boot.

The first public image, **v0.1.0**, was published on 04/12/2026. The payload
and the image both move faster than that tag — build a fresh image with
`iso/bin/kestrel-iso-make` if you want the current tree.

## Repositories

| Repository | What it is |
|---|---|
| [`kestrel`](https://github.com/kestrel-distro/kestrel) | Distribution payload: `kestrel-*` commands, the Quickshell desktop, Hyprland/foot/fish defaults, 24 themes, installer scripts, manual and tests. |
| [`iso`](https://github.com/kestrel-distro/iso) | Live ISO builder: archiso profile, installer and configurator, VM boot helper, verify/sign/release tools. |
| [`kernel`](https://github.com/kestrel-distro/kernel) | `linux-kestrel` recipe, the hint patch, CI and the `bench/` harness. |
| [`desktop`](https://github.com/kestrel-distro/desktop) | `kestrel-desktop` metapackage and the matched Hyprland library closure. |
| [`foot`](https://github.com/kestrel-distro/foot) | foot fork that carries the hint through the terminal's process tree. |
| [`hyprland`](https://github.com/kestrel-distro/hyprland) | Hyprland fork: hint publication, idle heap reclaim and the blur/rule fixes the shell depends on. |
| [`quickshell`](https://github.com/kestrel-distro/quickshell) | Quickshell fork: lean build, hint publication, jemalloc reclaim and the `qs:` QML interceptor. |
| [`scx`](https://github.com/kestrel-distro/scx) | `scx_kestrel` (scx_layered fork) and the baked layer set. |
| [`scx-loader`](https://github.com/kestrel-distro/scx-loader) | Loader fork that knows `scx_kestrel`; packaged as `scx-tools-kestrel`. |
| [`qtbase`](https://github.com/kestrel-distro/qtbase) | Qt base branch with Wayland explicit sync (`linux-drm-syncobj-v1`). |
| [`zen-browser`](https://github.com/kestrel-distro/zen-browser) | Zen overlay fork carrying `kestrel/firefox-kestrel-hint.patch` and its apply check. |
| [`firefox`](https://github.com/kestrel-distro/firefox) | Upstream Firefox mirror that hosts the `kestrel/hint` branch the patch is generated against. |
| [`linux-cachyos`](https://github.com/kestrel-distro/linux-cachyos) | Mirror of the CachyOS kernel recipe `linux-kestrel` adapts. |
| [`vault`](https://github.com/kestrel-distro/vault) | Portable LUKS2 vault baked into an ISO, and the tools that build, inject and unlock it. |
| [`packages`](https://github.com/kestrel-distro/packages) | Signed pacman `[kestrel]` overlay published to GitHub Pages. |
| [`docs`](https://github.com/kestrel-distro/docs) | Architecture, packaging, publishing and maintenance documentation. |
| [`.github`](https://github.com/kestrel-distro/.github) | This profile and the organization-wide community files. |

## Build and install

- **Image:** `iso/bin/kestrel-iso-make` (add `--local-source` to build from the
  sibling `kestrel` and `kernel` checkouts), boot it with
  `iso/bin/kestrel-iso-boot`, verify a build against its shell source with
  `iso/bin/kestrel-iso-verify`.
- **Payload:** `kestrel/install/kestrel-base.packages`,
  `kestrel-aur.packages` and `kestrel-source.packages` describe everything the
  image contains. Source packages are built at ISO time from their repositories.
- **Updates:** rolling Arch. Kestrel's own packages come from `[kestrel]` and
  use distinct names (`linux-kestrel`, `hyprland-kestrel`,
  `quickshell-kestrel`, `scx-kestrel`, ...) that conflict with the Arch ones.
  `sudo pacman -Syu` plus an AUR helper is the whole update story; every upgrade
  records a Btrfs snapshot that Limine can boot back to.

## Measuring

`kernel/bench/run` and `bench/compare` measure CPU/scheduler behaviour in the
VM. `kestrel-bench` (payload, dev-only) runs the bridge checks, the
`scx_bpfland` vs `scx_kestrel` A/B, a foot worker matrix and peak PSS sampling
for the shipped desktop apps. A change that does not move a metric does not
ship.

## Standards

- Changes ship with tests where the project can test them.
- English in commits, code and documentation.
- History is never rewritten.
- Everything runs on the VM, never on a maintainer's daily machine.

## Status

v0.1.0 is published and installs end to end: the image boots the Kestrel kernel,
**Install Kestrel** writes it to disk (encrypted by default), and the installed
system boots to SDDM with the Kestrel desktop and no failed units. The hint
bridge (`linux-kestrel` + `libkestrel-hint` + `scx_kestrel`) is implemented and
exercised by `kestrel-bench`, and `scx_kestrel` is the session default. The
portable vault ships in the image and in [`vault`](https://github.com/kestrel-distro/vault).

Known rough edges are tracked in the payload's
[manual](https://github.com/kestrel-distro/kestrel/tree/main/manual) and
[`docs/11-troubleshooting.md`](https://github.com/kestrel-distro/docs/blob/main/11-troubleshooting.md).

## Contributing and security

See
[CONTRIBUTING.md](https://github.com/kestrel-distro/.github/blob/main/CONTRIBUTING.md),
[SUPPORT.md](https://github.com/kestrel-distro/.github/blob/main/SUPPORT.md) and
[SECURITY.md](https://github.com/kestrel-distro/.github/blob/main/SECURITY.md).
Maintainer documentation lives in
[`kestrel-distro/docs`](https://github.com/kestrel-distro/docs).
