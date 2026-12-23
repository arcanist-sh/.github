<a href="https://arcanist.sh">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/org-banner-dark.png">
    <img src="assets/org-banner-light.png" alt="arcanist.sh: Haskell tooling for the age of AI-authored code. When generating code is cheap, correctness has to be checkable.">
  </picture>
</a>

arcanist.sh builds the Haskell tools that make correctness checkable, in Rust and in
public: a fast toolchain, a compiler built to check everything it can, and a registry
where verification accumulates.

<table>
  <tr>
    <td width="33%"><a href="https://github.com/arcanist-sh/hx"><img src="assets/tile-hx.png" alt="hx: the whole toolchain. Installs GHC and Cabal, builds, tests, formats, locks and publishes."></a></td>
    <td width="33%"><a href="https://github.com/arcanist-sh/bhc"><img src="assets/tile-bhc.png" alt="bhc: a compiler built to check. Native code through LLVM, WebAssembly for WASI, a runtime profile per build."></a></td>
    <td width="33%"><a href="https://github.com/arcanist-sh/registry"><img src="assets/tile-registry.png" alt="registry: packages, signed and checked. A registry cabal reads next to Hackage; every version built and attested by bhc."></a></td>
  </tr>
</table>

### [hx](https://github.com/arcanist-sh/hx) · the whole Haskell toolchain in one fast binary

Installs GHC and Cabal, builds, tests, formats and lints, pins every dependency by hash,
and publishes packages. It drives GHC and Cabal rather than replacing them, and gives AI
agents the same commands over MCP.

```bash
curl -fsSL https://arcanist.sh/hx/install.sh | sh
hx init my-app && cd my-app && hx run
```

- 5.6× faster cold builds than cabal, [measured](https://arcanist.sh/hx/benchmarks/)
- Lockfiles that pin sources by SHA-256; `--locked` for CI
- Workspaces, `hx install`, coverage, profiling, publishing, managed GHC and bhc toolchains

<img src="assets/hx-session.png" alt="A terminal session: hx init shapes, hx add containers, hx build (built in 2.2 s), hx run printing the program's output, and hx lock creating hx.lock with 9 packages." width="720">

### [bhc](https://github.com/arcanist-sh/bhc) · the Basel Haskell Compiler

A clean-slate compiler for the Haskell you already write, in beta. Native code through
LLVM, WebAssembly for WASI, and a runtime profile chosen per build. Type classes are
elaborated into explicit dictionaries, so every definition's meaning is spelled out.

- All 221 modules of Pandoc type-check and compile; its Markdown reader and HTML writer run
- 236 / 243 WebAssembly fixtures byte-identical to native
- [Where bhc stands](https://arcanist.sh/bhc/status/), measured, with the caveats

<img src="assets/bhc-session.png" alt="A terminal session: bhc 0.2.35 compiles Main.hs to a native binary, the binary prints its output, and diff against runghc shows the output is identical to GHC 9.8.4." width="720">

Or try it without installing anything: the [playground](https://arcanist.sh/bhc/playground/)
runs bhc itself, compiled to WebAssembly, in your browser.

<a href="https://arcanist.sh/bhc/playground/"><img src="assets/bhc-playground.png" alt="The bhc playground at arcanist.sh: a Fibonacci program, compiled in 65 ms and run in 1 ms in the browser, with its output below." width="720"></a>

### [registry](https://github.com/arcanist-sh/registry) · packages, signed and checked

A Haskell package repository plain cabal reads next to Hackage, signed with
hackage-security. hx publishes to it, and the
[bhc verifier](https://github.com/arcanist-sh/bhc-verifier) builds every new version and
records the result beside the package: the first piece of a commons where a check that
ran once is recorded instead of repeated.

### Where this goes

A checkable toolchain, meaning made explicit, verification that accumulates, and then
[the commons](https://arcanist.sh/commons/): definitions named by what they mean and the
contract they run under, each carrying a record of what was checked. The reasoning is in
the [manifesto](https://arcanist.sh/manifesto/).

| | |
|---|---|
| [arcanist.sh](https://arcanist.sh) | Website and blog |
| [docs.arcanist.sh](https://docs.arcanist.sh) | Documentation for hx and bhc |
| [registry.arcanist.sh](https://registry.arcanist.sh) | Browse the package registry |
| [vellum](https://github.com/arcanist-sh/vellum) · [brutalist-blueprint](https://github.com/arcanist-sh/brutalist-blueprint) | The Zola themes behind arcanist.sh and the original bhc site |
| [@raskell_io](https://x.com/raskell_io) | X |
