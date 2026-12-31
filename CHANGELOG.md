# Changelog

All notable changes to `chess_pgn_fen` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Hybrid Fancy Magic Bishop + Kindergarten Rook Bitboards (`bishop_magic.blood`, `attacks.blood`):**
  - Replaced branchy 8-ray `trailing_zeros`/`leading_zeros` sliding scans with compile-time **Fancy Magic Bitboard** tables for bishops (`BISHOP_MAGIC_TABLE`, 5,248 entries / 42 KiB, single `imul` + packed `(offset << 6) | shift` metadata) and L1-resident **Kindergarten Bitboards** for rooks (`FIRST_RANK_ATTACKS` + `FILE_ATTACKS_A`, 8 KiB total, 1 `imul` with 2-way rank/file ILP) — ~50 KiB total static tables with zero runtime init and zero `bswap` (optimal for both x86_64 and WASM32).
  - Added `ROOK_EMPTY_MASK` / `BISHOP_EMPTY_MASK` short-circuit masks and zero-branch specialized `line_ortho_raw` / `line_diag_raw` / `between_ortho_raw` / `between_diag_raw` ray helpers.
- **Zero-Copy Color-Specialized Make/Unmake Perft Engine (`movegen.blood`, `board.blood`):**
  - Eliminated `MoveList` (1 KiB stack zero-init + move packing), 96-byte `Position` copies, Zobrist hashing, and clock updates during `perft` via a compact `@derive(Copy)` `FastPos` mutated in-place by `mut fp: FastPos` Make/Unmake (`perft_recurse_white` / `perft_recurse_black`).
  - Added `depth == 1` leaf bulk counters (`perft_count_white` / `perft_count_black`) with split `pinned_ortho` / `pinned_diag` masks (skipping orthogonally-pinned bishops and diagonally-pinned rooks, and computing only the active pin axis for pinned queens), X-ray pin short-circuiting, lazy king-safety evaluation, constant castling pawn/king threat masks, 100% bitboard-parallel pawn counting (including pinned pawns), and a 2-`popcount()` disjoint pawn union (`(p1_ok | p2 | cl).popcount() + cr.popcount()`).
  - Split interior recursion targets into `quiets = att & empty_bb` (2 XORs + recurse + 2 XORs, `rem & (0 - rem)` lowest-bit isolation without `trailing_zeros`) and `caps = att & them_bb` (branchless captured-role save/restore).
  - Upgraded `generate_legal_moves_into`, `attackers_to_occ`, `is_square_attacked_occ`, and `is_ep_legal` with slider empty-mask short-circuits, shared `direct_r`/`direct_b` check/pin reuse, pre-filtered `unsafe_pk`, and `@inline(always) @overflow(wrap)` hot helpers.
- **Verification:** 4.74× reduction in VM BIR kernel steps on the 42-position Perft benchmark fixture (`51,543,867 -> 10,866,476` steps), bit-exact FNV-1a (`10563168887587580436`), 0 heap allocations (`@budget(max_heap_allocs: 0)`), 0 `unsafe`, `caps: []`, and 23/23 VM tests passing (including all 6 CPW Perft positions).

## [0.1.0] - 2026-12-30

### Added
- **64-Bit Bitboard Board Core & Deterministic Zobrist Hashing (`board.blood`, `zobrist.blood`, `error.blood`):**
  - Compact value types `Color`, `Role`, `Piece`, `Square` (`a1=0..h8=63`), `CastlingRights`, `MoveFlag`, `Move` (`@derive(Copy, Eq, Ord, Hash, Show)`), fixed-capacity zero-alloc `MoveList` (`[Move; 256]`), `@derive(Copy)` `Position` (6 piece bitboards + 2 color bitboards + turn, castling, ep square, clocks, incremental `zobrist_hash`), `GameStatus`, and 28-variant `ChessError`.
  - Deterministic Polyglot-structured 64-bit Zobrist tables (781 SplitMix64 `const` keys), O(1) incremental updates in `play_move`, full `zobrist_recompute`, and FIDE Article 9.2 `zobrist_repetition_key`.
- **100% Legal FIDE Move Generation & Perft (`attacks.blood`, `movegen.blood`):**
  - Precomputed compile-time `const` attack tables (`KNIGHT_ATTACKS`, `KING_ATTACKS`, `WHITE_PAWN_ATTACKS`, `BLACK_PAWN_ATTACKS`, 8 directional sliding rays `RAY_N..RAY_SW`, `CASTLING_MASK`) and branchless/intrinsic-backed `rook_attacks`, `bishop_attacks`, and `queen_attacks`.
  - Full FIDE legality handling checks, double checks, absolute pins, castling attack/path/rook-capture checks, en passant horizontal/diagonal pin and check-evasion legality, pawn promotions, terminal `game_status` (`Playing`, `Checkmate`, `Stalemate`, `InsufficientMaterial`, `FiftyMoveRule`, `SeventyFiveMoveRule`), zero-alloc `perft`, `perft_verify_zobrist`, and `perft_divide`.
- **FEN & EPD Parsers and Formatters (`fen.blood`):**
  - Strict 6-field `parse_fen` / zero-alloc `parse_fen_bytes` / `format_fen` validating all FIDE structural invariants (rank/file counts, single king per side, no back-rank pawns, castling consistency, valid en passant target & enemy pawn, opponent king not in check).
  - Full 4-field EPD parser & formatter (`parse_epd`, `format_epd`) with typed `bm`, `am`, `id`, `ce`, `pv`, `hmvc`, `fmvn`, and arbitrary quoted/unquoted `;`-terminated operations.
- **SAN & PGN Engine + Replay + JSON Export (`san.blood`, `pgn.blood`):**
  - Zero-alloc `parse_san_bytes` / `parse_san` and canonical FIDE/PGN `move_to_san` with exact minimal disambiguation (`Nbd2`, `N1d2`, 3-queen `Qh4e1`, pin-aware) and automatic `+`/`#` suffixes.
  - Multi-game PGN parser (`parse_pgn`, `parse_pgn_games`) supporting Seven Tag Roster & supplemental tags (`[FEN "..."]`, `\"`/`\\` escapes), UTF-8 BOM, `%` escape lines, `{...}` and `;...` comments, NAGs (`$0..$255` and `!`/`?`/`!!`/`??`/`!?`/`?!`), recursive RAV variations guarded by `MAX_VARIATION_DEPTH = 32`, canonical 80-column `format_pgn`, `replay_game` with collision-proof FIDE Art. 9.2 threefold/fivefold repetition detection, `validate_game_with_variations`, and RFC 8259 JSON export (`game_to_json`, `replay_to_json`) via `std.json.Writer`.
- **UCI Protocol Parser & Formatter (`uci.blood`):**
  - Zero-alloc `parse_uci_move_bytes` / `move_to_uci`, complete GUI-to-engine `UciCommand` (including `position`, `go` with `perft`, `setoption`, `register`), and engine-to-GUI `UciResponse` (`id`, `uciok`, `readyok`, `bestmove`, `copyprotection`, `registration`, `info`, `option`).
- **Verification Suite (`*_tests.blood`):**
  - 23 Blood tests covering exact CPW Perft counts across all 6 reference positions (up to depth 4 = 197,281 nodes) + Zobrist parity, Morphy's Opera Game (1858), Anderssen's Immortal Game (1851), threefold/fivefold repetition, 3-queen SAN disambiguation, EPD, UCI, `@budget(max_heap_allocs: 0)` proofs on all core hot paths, and `std.Tape` random legal playout property & arbitrary byte fuzz tests.
