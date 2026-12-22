# Changes from upstream

This is the Asciiverse packaging of New BSD Games by abakh and contributors
(CC0, public domain), from [abakh/nbsdgames](https://github.com/abakh/nbsdgames),
the `upstream` remote. The `asciiverse` branch starts from upstream's tag
v6.0.3 (2026-10-05) and is built from upstream's `master` at `600fc8b`
(2026-11-22), merged on 2026-12-06.

In the Asciiverse catalog each game is its own title, credited as part of
New BSD Games. The `nbsdgames` menu is not built: av is the menu.

## Code

- **Scores on Windows.** When the system score folder (`/var/games`) cannot
  be written, the games keep scores in `~/.<game>_scores`. Windows has no
  `HOME`, so that path was built from a null pointer; it now falls back to
  `USERPROFILE`.

- **Centred in the terminal.** The games draw from the top left corner, so
  on a big terminal the board sat in a corner. `src/centre.h`, included from
  `common.h`, swaps `stdscr` for a pad when curses starts, so the games draw
  exactly as before; `refresh()` and `getch()` then show the drawn area of the
  current screen centred, a resized terminal re-centres it (the games never
  see `KEY_RESIZE`), and mouse positions are translated back. The area grows
  at once while the game keeps drawing over it but shrinks only after the
  drawing has stayed smaller for two seconds, so a passing message does not
  move the board while a lasting change re-centres it (battleship's wide
  placement instructions no longer push the game board left), and it
  starts over when the game moves to another screen (from a question to the
  board, or to a help page). A terminal smaller than the game shows its top
  left part, as before. Two games needed a line or two: `jewels` laid itself
  out from the terminal size (board centred by `COLS`, keys on the bottom
  line) and now has a fixed layout; `sjump` draws its next squares past its
  80x24 field, so it caps the measured area at the field.

- **Battleship is Salvo here.** The name Battleship is Hasbro's, so the game
  plays under the pencil-and-paper game's old name: `salvo` is its catalog id
  and binary (a third column in `asciiverse/games.txt`), and the logo on its
  three screens draws an S and ALVO where it drew B and ATTLESHIP. The source
  file keeps abakh's name, and the ship class is still a battleship.

## Packaging (new files)

- `asciiverse/games.txt`: the catalog id and binary of each of the 22
  games. `sos` is published as `nbsd-sos`, because `sos` is also Red Hat's
  system report tool and av links each title into `~/.local/bin` by id.
- `asciiverse/build.sh`: builds every game into `out/` with the compiler and
  curses library given in the environment.
- `asciiverse/package.sh`: one archive per game and target in `dist/`, the
  binary at the top beside its man page, LICENSE and README.md.
- `.github/workflows/release.yml`: static Linux builds in Alpine (x86_64,
  aarch64), macOS (x86_64, arm64, both on the Intel runner) and Windows
  cross-built against PDCurses 3.9 (x86_64 with MinGW-w64; ARM64, since
  v6.0.3+20261122-av.3, with llvm-mingw 20261202, pinned by checksum),
  plus SHA256SUMS, on a tag.
- `asciiverse/record/`: the drivers that play each game for its catalog
  preview, reading the screen through pyte (`rec.py` is shared; its
  `origin`, `grid` and `cells` find the centred game on the screen), and
  `asciiverse/casts/`, the 100x30 previews they recorded.

## Not built

- System packages: New BSD Games is already packaged by Debian, Ubuntu,
  openSUSE, Alpine, Nix, Homebrew, FreeBSD and pkgsrc, and is in the AUR
  (https://repology.org/project/nbsdgames/versions, checked 2026-10-13).
