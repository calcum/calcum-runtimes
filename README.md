# calcum-runtimes

Pinned OCI solver containers, seccomp profiles, and Colab environment locks for **Calcum** (`https://calcum.org`).

- Primary repo: `https://git.exil.es/calcum/calcum-runtimes`
- License: dual-licensed under `MIT OR Apache-2.0` (bundled upstream solvers keep their own OSI licenses, such as GPLv2 for Quantum ESPRESSO).

## Milestone 1 Runtime

- `containers/qe-7.2/Containerfile`: reproducible multi-stage `linux/amd64` Debian Bookworm image bundling upstream Quantum ESPRESSO `7.2` (`pw.x`) and the Rust `calcum-entry` entrypoint (`x86_64-unknown-linux-gnu`).
- `seccomp/seccomp-solver.json`: restrictive syscall profile paired with rootless Podman `--network=none --read-only --cap-drop=ALL`.
- `containers.lock.json`: records immutable `@sha256:` digests built and signed by Forgejo CI.
