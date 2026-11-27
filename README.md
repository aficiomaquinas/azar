<div align="center">

<img src="assets/banner.jpeg" alt="azar — hidden in the grid" width="100%">

[![CI](https://github.com/aficiomaquinas/azar/actions/workflows/ci.yml/badge.svg)](https://github.com/aficiomaquinas/azar/actions/workflows/ci.yml)
[![release](https://github.com/aficiomaquinas/azar/actions/workflows/release.yml/badge.svg)](https://github.com/aficiomaquinas/azar/releases/latest)
![Crates.io](https://img.shields.io/crates/v/azar)
[![Latest release](https://img.shields.io/github/v/release/aficiomaquinas/azar)](https://github.com/aficiomaquinas/azar/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Crates.io Downloads (latest version)](https://img.shields.io/crates/dv/azar)

**Cryptographically random, human-safe identifiers & secrets.**

</div>

Cryptographically random, human-safe identifier and secret generator.
Single static binary; the shell functions `rand32` / `rand58` are thin
wrappers around it.

## Why this exists

Common ways to generate a secret each carry a trade-off: web tools
(blind trust in a supply chain you cannot audit — and your secret leaving
the machine), shell one-liners gluing `openssl rand` (charset foot-guns,
wrapping bugs, nothing testable), and libraries that answer a different
question (UUID/ULID/KSUID solve *sortable identity*, not secrets).

**Don't roll your own crypto — and don't outsource your secrets to a webui
either.** The checksum and charset machinery comes from the rust-bitcoin
`bech32` crate (the BIP-350 reference implementation); entropy comes from
the operating system CSPRNG. Nothing here invents cryptography. What is new
is that a *perfectly up-to-spec* CLI for this finally exists: a fast static
binary, exact lengths, optimally dense yet human-safe charsets (no `1`, `b`,
`i`, `o` confusion), pipe-first ergonomics, fully auditable, zero network.
Your secret never leaves your machine, and you can read every line.

Cryptocurrency libraries solved this format problem years ago; the novelty
is a CLI that applies them to everyday secrets, built on standards by
default.

## Design

- **bech32m** output follows **BIP-350** (checksum constant `0x2bc830a3`)
  via the [`bech32` crate](https://crates.io/crates/bech32) (rust-bitcoin) —
  no hand-rolled crypto. The BCH checksum guarantees detection of any error
  affecting up to 4 characters (< 1e-9 false-negative beyond that).
- Entropy comes from the OS CSPRNG (`getrandom` crate — same source as
  `/dev/urandom` via the standard library path).
- Length sampling is **bit-level**: exactly 5 entropy bits per output
  character, so `--length N` is **exactly N characters, always**.
- **Checksummed whenever the length allows**: 6-char checksum + at least
  1 payload char (bare >= 7, prefixed >= `overhead + 1`), so
  `azar -l N | azar --verify` holds for every checksummed output.
  Shorter requests are still produced — checksum-less and NOT verifiable
  (permissive default: no length breaks a pipe); `--checksum` turns that
  fallback into an error instead.
- Charset excludes `1`, `b`, `i`, `o` (visual ambiguity) and is all-lower:
  safe for double-click, URLs, and voice.

## Install

Preferred — via cargo, straight from crates.io:

```bash
cargo install azar
```

Optionally, from git instead:

```bash
cargo install --git https://github.com/aficiomaquinas/azar
```

Or grab a prebuilt static binary from
[Releases](https://github.com/aficiomaquinas/azar/releases) — `tar.gz` for
Linux (x86_64/aarch64, musl) and macOS (both arches), `.zip` for Windows,
each with a sidecar `.sha256` checksum file.

From a local checkout:

```bash
cargo install --path .
```

## Usage

```bash
azar                                 # BARE bech32m: <payload><ck6>, 256-bit (58 chars)
azar -l 12                           # exactly 12 chars, bare + checksum
azar -l 7 -n | wl-copy               # shortest verifiable token (1 char + 6 ck)
azar -P r32                          # namespace: r321<payload><ck6> (standard form)
azar -m 128 --standard --checksum   # strict guarantees: entropy, form, verifiability
azar -f bech32 -P legacy             # classic BIP-173 checksum (needs -P)
azar -f base58 -l 15                 # base58 / base58check / base64 / hex
azar -f hex -l 7                     # odd lengths exact
echo "<token>" | azar --verify       # validates bare AND standard forms
```

Note: `-f base58check` computes its checksum over the whole payload —
combining it with `-l` truncates to length and voids that checksum. Omit
`-l` when the check must hold.

### Strict guarantees (opt-in)

The default is deliberately **permissive**: `azar -l 4` prints 4
characters and never breaks a pipeline. What the default does NOT
guarantee is documented here and in `--help`, and every guarantee is its
own flag:

| flag | guarantees | on violation |
|---|---|---|
| `-m N` / `--min-bits N` | effective entropy >= N bits (exact for bech32(m), 4 bits/char for hex, conservative for base58/base64) | stderr + exit 1, empty stdout |
| `--standard` | standard `<hrp>1<payload><ck>` form — bech32(m) only | stderr + exit 1, empty stdout |
| `--checksum` | verifiable output: rejects lengths that cannot carry the checksum and formats without one (incl. `base58check` with `-l`) | stderr + exit 1, empty stdout |

Failures are POSIX-conformant: message on stderr, non-zero exit status,
nothing on stdout — a failing strict flag empties the pipe instead of
corrupting it. `--verify` itself stays BIP-faithful (it validates
well-formedness, not entropy): pair it with `--min-bits` for guarantees.

## Coin flips & random integers (pipe-first, bash-native)

`--flip` prints exactly `true` or `false` — the strings `test`/`if` consume
directly. If the CSPRNG fails it exits non-zero with an error on stderr
instead of fabricating a result, so a failure is detectable via `$?`.
`-R MIN MAX` prints one uniform integer (rejection-sampled on the
CSPRNG, no modulo bias). Both verified against bash **and** zsh.

```bash
# branch on a fair coin
if [ "$(azar --flip)" = true ]; then echo heads; else echo tails; fi
azar --flip && do-a || do-b

# a fair die, an array index, a while-until loop
n=$(azar -R 1 6)
pick=${arr[$(azar -R 0 $((${#arr[@]} - 1)))]}
until [ "$(azar --flip)" = true ]; do :; done

# negative ranges work too (azar -R parses negative numbers)
v=$(azar -R -10 -2)

# five flips in a stream
seq 1 5 | xargs -I{} azar --flip
```

Effective entropy with `-l` is 5 bits per bech32 payload char (checksum
chars carry none; below the checksum floor every char is payload).
Guarantees are opt-in: `-m/--min-bits N` enforces >= N effective bits,
`--standard` the standard prefixed form, `--checksum` verifiable output.
Runtime errors go to stderr with exit code 1; CLI usage errors (unknown
flags, malformed arguments) exit 2, and `--verify` exits 0 only when
every token verifies.

## Shell wrappers

`~/.config/shell/functions.sh` (repo `shell-config`) wraps this binary:

```sh
rand32()  { exec azar "$@"; }
rand58()  { exec azar -f base58 "$@"; }   # transitional; maps flags
```

## Development

```bash
cargo test        # unit + BIP-350 vectors (incl. exhaustive single-char
                  # mutation detection) + proptest length contracts
cargo clippy -- -D warnings
cargo fmt --check
cargo audit
```

## License

MIT
