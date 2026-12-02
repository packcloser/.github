# Packcloser

Third-party dependencies, built and shipped: pinned, reproducible, verifiable.

When a tool or a library we depend on has no channel that we can pin and verify on every
platform we run, we build it here. A package is upstream's software, built from upstream's
sources at a pinned release, with every input to the build a pin. Its releases carry
checksums and a build provenance attestation, so a consumer checks what it installs against
the commit that built it.

**The software is upstream's.** A bug in it is theirs to fix, and their fix reaches a package
with their next release. What is ours is the build, the pins and the release.

## Packages

- [**curl**](https://github.com/packcloser/curl) — curl with dependable TLS 1.3 for every
  platform, packaged from [curl-for-win](https://github.com/curl/curl-for-win)'s own builds:
  the Windows packages imported and sigstore-verified, linux and macOS built at an audited
  pin.
- [**graphviz**](https://github.com/packcloser/graphviz) —
  [Graphviz](https://gitlab.com/graphviz/graphviz) built two ways: `dot`, the native
  program, for linux, windows and macOS, and `libgraphviz.a`, a static library for
  `wasm32-wasip1`, for a program that links Graphviz and runs it as a WebAssembly module.
- [**openssh**](https://github.com/packcloser/openssh) — OpenSSH for macOS with security
  keys built in: the client set, the agent and an off-by-default user-scoped server, as one
  relocatable package.
- [**testbin**](https://github.com/packcloser/testbin) — test-only builds of C tools that
  other repositories need in their tests. Not supported packages: nothing there is
  maintained for other uses.

## Contributing & support

Projects here are provided as-is, best-effort, without warranty.

- [Contributing guide](https://github.com/packcloser/.github/blob/main/.github/CONTRIBUTING.md)
- [Security policy](https://github.com/packcloser/.github/blob/main/.github/SECURITY.md)
- Bugs and ideas go to the issue tracker of the repository they concern.

The sibling organizations [farcloser](https://github.com/farcloser) and
[forkcloser](https://github.com/forkcloser) hold the tooling these are built with and the
forks we maintain.
