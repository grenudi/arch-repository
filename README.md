# arch-repository - [grenudi]

One signed pacman repository for the Arch packages of grenudi's projects. The pacman section is
`[grenudi]`. Each project builds and tests its own packages and attaches them, unsigned, to its
release. This repository takes them, checks each against its release's sha256 list, signs them with
its one key and serves them from https://grenudi.github.io/arch-repository/. The
[package conveyor](https://github.com/linux-package-distribution-oco/conveyor) does the work
(`arch-repository.yml`). Here are only the declaration of what it takes
([`packaging/conveyor.toml`](packaging/conveyor.toml)), the public key and these install lines.

Signing key fingerprint: `9D20247C632A47A6AEEA6753C388B6405FCCD5BE`. It is a key of this repository alone, certified by the
author's own key `BE108B810C249539A73700B0B81624403236590D`.

## Use it

On Arch, CachyOS, Manjaro and the like, trust the key once and add the section:

<!-- snippet:repo-pacman -->
```sh
curl -fsSL https://grenudi.github.io/arch-repository/key.asc -o /tmp/grenudi-repo.asc
sudo pacman-key --add /tmp/grenudi-repo.asc
sudo pacman-key --lsign-key 9D20247C632A47A6AEEA6753C388B6405FCCD5BE
printf '\n[grenudi]\nServer = https://grenudi.github.io/arch-repository/$arch\nSigLevel = Required\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Sy
```

Then install any of its packages, for example `sudo pacman -S lem`. `pacman -Syu` updates them
with the rest of the system. The section goes last in pacman.conf, so Arch's own repositories keep
their names; no package here has a name core or extra has.

## Packages

| Package | Built and tested by | Release taken |
|---|---|---|
| nil | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch/nil) | the newest nil-v* |
| dts-lsp | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch/dts-lsp) | the newest dts-lsp-v* |
| kconfig-lsp | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch/kconfig-lsp) | the newest kconfig-lsp-v* |
| checkmake | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch/checkmake) | the newest checkmake-v* |
| mcp-language-server | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch/mcp-language-server), with the fixes rust-ide-one needs | the newest mcp-language-server-v* |
| rust-ide-one | [grenudi/rust-ide-one](https://github.com/grenudi/rust-ide-one) (packaging/arch), the IDE itself, on the five above and Arch's zed and rust-analyzer | the newest v* |
| qlot | [grenudi/lem-arch](https://github.com/grenudi/lem-arch) (packaging/arch/qlot), the Lisp library manager Lem's build needs | the newest qlot-v* |
| lem | [grenudi/lem-arch](https://github.com/grenudi/lem-arch) (packaging/arch/lem), the Common Lisp editor and IDE: `lem` (window) and `lem-ncurses` (terminal) | the newest lem-v* |
| pipewire-low-latency | [grenudi/low-latency-arch](https://github.com/grenudi/low-latency-arch) (packaging/arch/pipewire-low-latency), PipeWire's services at the top CPU and I/O weight | the newest pipewire-low-latency-v* |
| proton-wine-low-latency | [grenudi/low-latency-arch](https://github.com/grenudi/low-latency-arch) (packaging/arch/proton-wine-low-latency), Steam's games at the top CPU and I/O weight | the newest proton-wine-low-latency-v* |
| scx-lavd-gaming | [grenudi/low-latency-arch](https://github.com/grenudi/low-latency-arch) (packaging/arch/scx-lavd-gaming), scx_lavd in gaming mode as scx_loader's boot default | the newest scx-lavd-gaming-v* |
| btrfs-dynamic-reclaim | [grenudi/system-settings-arch](https://github.com/grenudi/system-settings-arch) (packaging/arch/btrfs-dynamic-reclaim), btrfs's dynamic reclaim of data block groups on for every btrfs mounted at boot, one tmpfiles.d line | the newest btrfs-dynamic-reclaim-v* |
| lpoco-lab-host | [linux-phone-oco/lab-tools](https://github.com/linux-phone-oco/lab-tools) (packaging/arch/lpoco-lab-host), the lab host's fixed part: the phone share unit and its helper; each lab's own values stay a local package | the newest lpoco-lab-host-v* |

The page at https://grenudi.github.io/arch-repository/ lists the versions it serves now.

## osctrl moved to osctrl's own repository

osctrl is no longer served here. osctrl now publishes its own signed Arch repository, `[osctrl]` at
https://packages.osctrl.net/arch/, built with each osctrl release. grenudi/osctrl-arch, which built
the osctrl this repository served until 0.7.1-2, is archived.

An osctrl installed from `[grenudi]` stays installed, but gets no more updates from here. To move it,
add `[osctrl]` with the lines on https://packages.osctrl.net/arch/, then:

```sh
sudo pacman -Syu osctrl
pacman -Si osctrl | grep '^Repository'   # Repository : osctrl
```

## Add a package

1. The project releases it with the conveyor's `arch-release.yml` (its packages and
   `arch-packages.sha256` attached to each release).
2. A pull request here adds a `[[take]]` to `packaging/conveyor.toml`: the package, the project
   and the release (`latest`, a tag, or a tag pattern such as `nil-v*`). Its name must not be one that core or extra has.

The repository runs every six hours, on a change to the declaration or this README, and by hand
(`gh workflow run repos.yml -R grenudi/arch-repository`). A package whose release cannot be taken
keeps its last good version, and the run says which one.
