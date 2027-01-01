# `chess_pgn_fen`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/chess-pgn-fen/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/chess-pgn-fen/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/chess-pgn-fen@v0.2.0 --name chess_pgn_fen`
> **Docs & Benchmarks:** [blood-libs.github.io/chess-pgn-fen/](https://blood-libs.github.io/chess-pgn-fen/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.149 ms | 0.405 ms | **Blood 2.72× faster** |
| WASM32 `Oz` gz | 21.7 KiB | 144.2 KiB | -85% |
| Native ELF / RSS | 239.5 KiB / 1668 KiB | 1085.8 KiB / 2660 KiB | -78% ELF |
| LLVM Tests | 23/23 passed (1.52s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) 64-bit bitboard chess rules engine, Perft verifier, deterministic Zobrist hasher, FEN/EPD parser & formatter, SAN/PGN (Seven Tag Roster, RAV, NAG, comments, multi-game archives, full replay, threefold/fivefold repetition, RFC 8259 JSON export) engine, and UCI protocol parser & formatter.

- **Pure & Capability-Free:** `caps: []`, `0 unsafe`, `0 extern service`, zero OS/disk/clock I/O, zero external dependencies (standard library `std` only).
- **Portable:** Compiles and passes on native LLVM targets, the Blood BIR VM (`--engine vm`), and freestanding `wasm32-unknown-unknown`.
- **Zero-Allocation Hot Paths:** Proven under `@budget(max_heap_allocs: 0)` for `parse_fen_bytes`, `generate_legal_moves_into`, `play_move`, `perft`, `parse_uci_move_bytes`, `parse_san_bytes`, `is_in_check`, and `game_status`.
- **Perft-Verified Legality:** Exact node counts verified across all 6 canonical Chess Programming Wiki (CPW) Perft reference positions (509,584+ leaf nodes) plus incremental vs. recomputed Zobrist hash parity at every visited node.

## Installation

Add `chess_pgn_fen` to your Blood `package.blood` (or workspace manifest):

```blood
Dep {
    name: "chess_pgn_fen"
    git: "https://github.com/Blood-Libs/chess-pgn-fen"
    tag: "v0.1.0"
}
```

## Quick Start

### 1. Bitboard Position, Legal Moves, Play & Perft

```blood
let pos: chess_pgn_fen.Position = chess_pgn_fen.Position.startpos()
assert chess_pgn_fen.perft(pos, 3u64) == 8902u64
assert chess_pgn_fen.perft(pos, 4u64) == 197281u64

let mv: chess_pgn_fen.Move = chess_pgn_fen.parse_san(pos, "e4")?
let next: chess_pgn_fen.Position = chess_pgn_fen.play_move(pos, mv)
assert next.zobrist_hash == chess_pgn_fen.zobrist_recompute(next)
assert chess_pgn_fen.format_fen(next)
    == "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1"
```

### 2. PGN Parsing, Replay, Repetition Detection & JSON Export

```blood
let pgn_src: str = """
[Event "Paris Opera House"]
[Site "Paris FRA"]
[Date "1858.??.??"]
[Round "?"]
[White "Paul Morphy"]
[Black "Duke Karl / Count Isouard"]
[Result "1-0"]

1. e4 e5 2. Nf3 d6 (2... Nc6 3. Bb5 a6) 3. d4 Bg4? $2
4. dxe5 Bxf3 5. Qxf3 dxe5 6. Bc4 Nf6 7. Qb3 Qe7 8. Nc3 c6 9. Bg5 b5?
10. Nxb5! cxb5 11. Bxb5+ Nbd7 12. O-O-O Rd8 13. Rxd7! Rxd7
14. Rd1 Qe6 15. Bxd7+ Nxd7 16. Qb8+!! Nxb8 17. Rd8# 1-0
"""

let game: chess_pgn_fen.PgnGame = chess_pgn_fen.parse_pgn(pgn_src)?
chess_pgn_fen.validate_game_with_variations(game)?
let replay: chess_pgn_fen.GameReplay = chess_pgn_fen.replay_game(game)?
assert replay.final_status == .Checkmate { winner: .White }

let canonical_pgn: str = chess_pgn_fen.format_pgn(game)      // 80-col wrapped
let game_json: str = chess_pgn_fen.game_to_json(game)        // RFC 8259 JSON
let replay_json: str = chess_pgn_fen.replay_to_json(game, replay)
```

### 3. EPD & UCI Protocol

```blood
let epd: chess_pgn_fen.EpdRecord = chess_pgn_fen.parse_epd(
    "2rr3k/pp3pp1/1nnqbN1p/3pN3/2pP4/2P3Q1/PPB4P/R4RK1 w - - bm Qg6; id \"WAC.001\"; ce +650;"
)?
let cmd: chess_pgn_fen.UciCommand = chess_pgn_fen.parse_uci_command(
    "position startpos moves e2e4 e7e5 g1f3"
)?
let resp: chess_pgn_fen.UciResponse = chess_pgn_fen.parse_uci_response(
    "info depth 24 score cp 42 lowerbound nodes 9876543 pv e2e4 e7e5"
)?
```

## Module Overview

| Module | Responsibility |
|---|---|
| `error.blood` | `ChessError` enum (28 structured error variants with byte offsets) and `ChessError.format` |
| `board.blood` | `Color`, `Role`, `Piece`, `Square` (`a1=0..h8=63`), `CastlingRights`, `MoveFlag`, `Move`, zero-alloc `[Move; 256]` `MoveList`, `@derive(Copy)` `Position`, `GameStatus` |
| `zobrist.blood` | 781 deterministic 64-bit SplitMix64 constants in Polyglot layout (`ZOBRIST_PIECES`, `ZOBRIST_CASTLING`, `ZOBRIST_EP_FILE`, `ZOBRIST_SIDE`) + `zobrist_recompute` |
| `attacks.blood` | Compile-time `const` attack & directional ray bitboards (`KNIGHT_ATTACKS`, `KING_ATTACKS`, pawn attacks, 8 directional rays, `CASTLING_MASK`) and O(1) `rook_attacks`/`bishop_attacks`/`queen_attacks` |
| `movegen.blood` | 100% legal FIDE move generation, check/double-check/pin/en-passant-pin analysis, zero-alloc `play_move` with incremental Zobrist hashing, `zobrist_repetition_key`, `game_status`, `perft`, `perft_verify_zobrist`, `perft_divide` |
| `fen.blood` | Strict 6-field FEN parser/formatter (`parse_fen`, zero-alloc `parse_fen_bytes`, `format_fen`) and EPD parser/formatter (`parse_epd`, `format_epd`) |
| `san.blood` | Zero-alloc `parse_san_bytes` / `parse_san` and canonical FIDE/PGN `move_to_san` with exact minimal disambiguation (`Nbd2`, `N1d2`, `Qh4e1`, pin-aware) and automatic `+`/`#` suffixes |
| `pgn.blood` | Multi-game PGN parser (`parse_pgn`, `parse_pgn_games`), STR/tags/escapes, `{...}` & `;...` comments, NAGs (`$0..$255`, `!`/`?`/`!!`/`??`/`!?`/`?!`), RAVs (`MAX_VARIATION_DEPTH = 32`), 80-col `format_pgn`, `replay_game` (FIDE Art. 9.2 repetition), `validate_game_with_variations`, `game_to_json` & `replay_to_json` via `std.json.Writer` |
| `uci.blood` | Zero-alloc `parse_uci_move_bytes` / `move_to_uci`, full GUI-to-engine `UciCommand` and engine-to-GUI `UciResponse` parsers & formatters |

## Specification Coverage & Perft Verification

| Position (CPW Perft Reference) | Verified Depths | Exact Node Counts | Zobrist Parity |
|---|---|---|---|
| Initial Position | d1, d2, d3, d4 | 20 / 400 / 8,902 / 197,281 | Exact (d3: 8,902 nodes) |
| Position 2 — Kiwipete | d1, d2, d3 | 48 / 2,039 / 97,862 | Exact (d2: 2,039 nodes) |
| Position 3 — En passant horizontal pin | d1, d2, d3, d4 | 14 / 191 / 2,812 / 43,238 | Exact (d3: 2,812 nodes) |
| Position 4 (+ Mirrored) — Promotions & Castling | d1, d2, d3 | 6 / 264 / 9,467 | Exact (d2: 264 nodes each) |
| Position 5 | d1, d2, d3 | 44 / 1,486 / 62,379 | Exact (d2: 1,486 nodes) |
| Position 6 | d1, d2, d3 | 46 / 2,079 / 89,890 | Exact (d2: 2,079 nodes) |

## Known Limitations

- Standard FIDE chess rules only; Chess960 (Fischer Random / Shredder-FEN castling files `A..H`) and chess variants (Crazyhouse, Atomic, Bughouse) are outside v0.1.0 scope.
- `blood-lint.json` allows `large_copy_struct` solely because `Position` is intentionally `@derive(Copy)` (88 bytes for 6 piece bitboards + 2 color bitboards + Zobrist hash + clocks) so `play_move` and Perft stay stack-only with zero heap allocations.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cozy-chess` 0.3.4 using identical fixtures, identical FNV-1a 64-bit output checksums (`10563168887587580436`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 99-chess-pgn-fen Benchmark Workload (FIDE FEN Parsing & Exact Perft Legal Move Generation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.149 ms/call | 0.405 ms/call | **Blood 2.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1668 KiB | 2660 KiB | -37% |
| **Native ELF binary** (stripped release) | 239.5 KiB | 1085.8 KiB | -78% |
| **Release build time** (cold) | 2.2s | 6.1s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.175 ms/call | 0.517 ms/call | **Blood 2.96× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 96.7 KiB / **23.4 KiB** | 1528.0 KiB / 102.6 KiB | -77% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 83.8 KiB / **21.7 KiB** | 1250.7 KiB / 144.2 KiB | -85% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (1.52s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.72× faster natively** (`0.149 ms` vs `0.405 ms`) and **Blood is 2.96× faster in WASM32** (-85% `Oz` gz), with `0 unsafe`, `caps: []`, -78% native ELF, and -37% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
