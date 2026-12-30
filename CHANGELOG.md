# Changelog

All notable changes to `chess_pgn_fen` are documented in this file.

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
