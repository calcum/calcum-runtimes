# calcum-runtimes

SHA-256-locked `conda-forge` solver environment manifests for **Calcum** (`https://calcum.org`).

- Primary repo: `https://git.exil.es/calcum/calcum-runtimes`
- Community read-only mirror: `https://github.com/calcum/calcum-runtimes`
- License: dual-licensed under `MIT OR Apache-2.0`.

## No Docker, No Binary Redistribution

Calcum runs solvers natively inside Linux `bubblewrap` (`bwrap --unshare-net --unshare-pid --clearenv`) using prebuilt upstream `conda-forge` binaries pinned by per-package SHA-256 lockfiles. The same lockfile runs on Linux workstations, Sub-Net internal workers, HPC clusters, and Google Colab.

This repository contains **lockfiles only** — it does not redistribute Quantum ESPRESSO binaries or pseudopotentials.

## Independent Upstream Notice & Citations

Calcum is an independent project and is **not affiliated with or endorsed by the Quantum ESPRESSO Foundation**. Upstream `qe` on `conda-forge` is licensed under `GPL-2.0-only`, and `micromamba` is licensed under `BSD-3-Clause AND MIT AND OpenSSL`.

Publications using verified Quantum ESPRESSO results must cite:

- P. Giannozzi et al., *J. Phys.: Condens. Matter* **21**, 395502 (2009)
- P. Giannozzi et al., *J. Phys.: Condens. Matter* **29**, 465901 (2017)
- P. Giannozzi et al., *J. Chem. Phys.* **152**, 154105 (2020)

## Locked Environments

- `envs/qe-7.2/lock.json` + `envs/qe-7.2/explicit-linux-64.txt`: pinned `qe=7.2` (`hac89879_4`), `openmpi=4.1.6`, `libopenblas=0.3.34`, `fftw=3.3.11`, `elpa=2021.11.002`, `hdf5=1.14.3` (38 packages).
- `runtimes.lock.json`: top-level runtime index recording `lock_sha256`, `pwx_sha256`, and `micromamba` SHA-256.
