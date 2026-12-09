# arch-repository - [grenudi]

The shared signed pacman repository (README.md): its declaration (`packaging/conveyor.toml`), its public key and its
install lines. The work - taking, checking, signing, publishing - is the package conveyor's
(linux-package-distribution-oco/conveyor, `arch-repository.yml`), which keeps this repository's decisions and backlog.

**Owner**: `b-cv-o--builder--conveyor--owner` - the lasting builder session of the package conveyor and of this
repository: its declaration, its workflow and how its packages are signed and served. The signing key is never
printed, copied or moved by an agent.
