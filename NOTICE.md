# Third-Party Notices and Specification References

`chess_pgn_fen` (`github:Blood-Libs/chess-pgn-fen`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/clock I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Standards and Reference Materials Implemented

### 1. FIDE Laws of Chess
- **Reference:** Fédération Internationale des Échecs (FIDE), *Laws of Chess* (<https://handbook.fide.com/chapter/E012023>)
- **Scope:** Complete legal move generation for all piece types, checks, double checks, absolute pins, castling rules (origin/transit/destination attack checks, rook-capture right revocation, queenside b-file non-attack exemption), en passant captures (including horizontal 5th/4th-rank pin and check-evasion en passant), pawn promotions (`Q`, `R`, `B`, `N`), checkmate, stalemate, insufficient mating material, 50-move rule, 75-move automatic draw (Art. 9.6.2), and threefold/fivefold repetition (Art. 9.2 / 9.6.1, including legal en passant availability equivalence).

### 2. Portable Game Notation (PGN) & Standard Algebraic Notation (SAN)
- **Reference:** Steven J. Edwards, *Standard: Portable Game Notation Specification and Implementation Guide* (March 12, 1994)
- **Scope:** Seven Tag Roster (`Event`, `Site`, `Date`, `Round`, `White`, `Black`, `Result`) and supplemental tags (`FEN`, `SetUp`, `ECO`, etc.) with `\"`/`\\` escaping, UTF-8 BOM and `%` escape-to-EOL lines, exact minimal FIDE/PGN SAN disambiguation (`Nbd2`, `N1d2`, `Qh4e1`) with automatic `+`/`#` generation, `{ ... }` and `; ...` comments, Numeric Annotation Glyphs (`$0..$255` plus `!`, `?`, `!!`, `??`, `!?`, `?!`), Recursive Annotation Variations `(...)` with depth guard (`MAX_VARIATION_DEPTH = 32`), multi-game archives, game termination markers (`1-0`, `0-1`, `1/2-1/2`, `*`), and canonical 80-column Export Format word wrapping.

### 3. Forsyth-Edwards Notation (FEN) & Extended Position Description (EPD)
- **Reference:** Steven J. Edwards, *PGN Specification §16.1 (FEN) & §16.2 (EPD)*
- **Scope:** Strict 6-field FEN parser (`parse_fen`, zero-alloc `parse_fen_bytes`) and canonical formatter (`format_fen`), validating all board invariants, castling consistency, en passant square & captured pawn presence, clocks, and opponent king check legality; 4-field EPD parser/formatter (`parse_epd`, `format_epd`) supporting `bm`, `am`, `id`, `ce`, `pv`, `hmvc`, `fmvn`, and custom `;`-terminated operations.

### 4. Universal Chess Interface (UCI) Protocol
- **Reference:** Stefan Meyer-Kahlen, *Description of the Universal Chess Interface (UCI)* (April 2006)
- **Scope:** Zero-allocation coordinate move notation (`e2e4`, `e7e8q`), all GUI-to-engine commands (`uci`, `debug`, `isready`, `setoption`, `register`, `ucinewgame`, `position`, `go` including `perft`, `stop`, `ponderhit`, `quit`), and all engine-to-GUI responses (`id`, `uciok`, `readyok`, `bestmove`, `copyprotection`, `registration`, `info`, `option`).

### 5. Chess Programming Wiki (CPW) Perft Reference Positions
- **Reference:** Chess Programming Wiki, *Perft Results* (<https://www.chessprogramming.org/Perft_Results>)
- **Scope:** Exact node-count verification across all six canonical CPW test positions — Initial Position (d1..d4 = 20 / 400 / 8,902 / 197,281), Position 2 Kiwipete (d1..d3 = 48 / 2,039 / 97,862), Position 3 en passant horizontal pin (d1..d4 = 14 / 191 / 2,812 / 43,238), Position 4 + mirrored (d1..d3 = 6 / 264 / 9,467), Position 5 (d1..d3 = 44 / 1,486 / 62,379), and Position 6 (d1..d3 = 46 / 2,079 / 89,890) — along with deterministic Polyglot-structured 64-bit Zobrist hashing verification at every node.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
