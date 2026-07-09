# Projects & Capstones — Control Flow

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Standard library only; heavy use of branching, loops, and `match`.

---

## 10 Beginner projects

1. **Number guessing game** — while loop, higher/lower hints, attempt counter.
2. **Simple calculator loop** — repeatedly read `a op b` until "quit".
3. **FizzBuzz variants** — configurable divisors/words.
4. **Multiplication table generator** — any range, aligned.
5. **Prime printer** — all primes below n (`for/else`).
6. **Rock-paper-scissors** — vs computer, best-of-N loop.
7. **Digit sum / digital root** calculator.
8. **Countdown timer** (text-based, using loops + `time.sleep`).
9. **Grade book** — read scores until sentinel, report average/max/min.
10. **Pattern printer** — triangles, pyramids, diamonds.

## 10 Intermediate projects

1. **Sieve of Eratosthenes** — primes up to n, timed.
2. **Matrix operations** — transpose, row/col sums, using nested loops and `zip`.
3. **Word frequency counter** — from a text file/string.
4. **Simple text menu system** — nested menus with `match`.
5. **Collatz explorer** — longest sequence under n.
6. **Newton's method root finder** — convergence loop with safety cap.
7. **Command interpreter** — `match`-based mini-language (add/sub/list/quit).
8. **Caesar cipher** — encrypt/decrypt with loops and modulo.
9. **Tic-tac-toe (2-player)** — game loop, win detection (nested loops).
10. **Log filter tool** — filter/transform lines by level with continue/guards.

## 5 Advanced projects

1. **Conway's Game of Life** — grid evolution, generations, ASCII animation.
2. **Maze solver (BFS/DFS with loops)** — find a path in a grid.
3. **Spiral/diagonal matrix traversals** — multiple traversal orders.
4. **Regex-free simple tokenizer** — scan a string char-by-char into tokens using a state machine (`match` on state).
5. **Turn-based combat engine** — state machine driving a battle loop.

## 3 Production-level projects

1. **`taskrunner` — a retry/backoff execution engine** (packaged, typed, tested): run callables with configurable retries, exponential backoff, jitter, and give-up policy; loop-else for "exhausted." ≥85% coverage.
2. **`gridlife` — Game of Life as a CLI app**: load patterns from files, step/animate, save states; clean loop architecture, tests for the rules.
3. **`cmdlang` — a tiny interpreter service** (FastAPI): POST a command string, `match`-parse and execute it, return JSON. Containerized.

---

## 🏆 ENTERPRISE CAPSTONE — "QuestEngine: A Text Adventure Game Engine"

A data-driven text-adventure engine: rooms, items, a player, and a command loop. It exercises *every* control-flow construct — the main game loop (`while`), command dispatch (`match`), branching game logic (`if/elif`), inventory iteration (`for`/`enumerate`), and guarded state transitions. A genuinely fun, portfolio-worthy project built on Module 02 alone.

### Requirements

**Functional**
- A **game loop** that reads player commands until "quit" or victory.
- **Command parser** using `match`: `go <dir>`, `look`, `take <item>`, `drop <item>`, `inventory`, `use <item>`, `help`, `quit` — with a wildcard for unknown input.
- **World model** loaded from a data file (JSON): rooms with descriptions, exits, and items.
- **Movement** with validity checks (can't go through walls) — branching + guards.
- **Inventory** management (take/drop/use) — list iteration.
- **Win/lose conditions** evaluated each turn.
- A **transcript log** of the session.

**Non-functional**
- Pure standard library (`json`, `dataclasses`, `argparse`, `logging`).
- Fully type-hinted; passes `mypy --strict`, `ruff`, `black`.
- ≥85% test coverage (the parser and game logic are pure functions → easy to test).
- Data-driven: adding a room/item requires editing JSON, not code.

### Architecture diagram

```
                 ┌──────────────────────────────┐
   player  ────▶ │        GAME LOOP (while)     │ ◀── reads commands
   input         │  read → parse → apply → render│
                 └───────────────┬──────────────┘
        ┌────────────┬───────────┼────────────┬───────────────┐
        ▼            ▼           ▼            ▼               ▼
   ┌─────────┐  ┌──────────┐ ┌────────┐  ┌──────────┐  ┌────────────┐
   │ parser  │  │  engine  │ │ world  │  │  player  │  │  renderer  │
   │(match on│  │(apply cmd│ │(rooms, │  │(location,│  │(describe   │
   │ command)│  │ → new    │ │ items, │  │ inventory│  │ room/state)│
   │         │  │ state)   │ │ exits) │  │ )        │  │            │
   └─────────┘  └──────────┘ └────────┘  └──────────┘  └────────────┘
        │            │            │            │              │
        ▼            ▼            ▼            ▼              ▼
   Command obj   branching/    loaded from   dataclass    text output
                 guards        world.json    state        + transcript
```

### Folder structure

```
questengine/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/questengine/
│   ├── __init__.py
│   ├── __main__.py
│   ├── loop.py          # the game loop (while)
│   ├── parser.py        # match-based command parsing → Command
│   ├── engine.py        # apply a command to game state (branching)
│   ├── world.py         # load rooms/items/exits from JSON
│   ├── player.py        # player state (dataclass)
│   ├── render.py        # describe room/inventory/state
│   └── data/world.json  # the game content
├── tests/
│   ├── test_parser.py
│   ├── test_engine.py
│   └── test_world.py
└── docs/design.md
```

### Implementation plan / milestones

- **M1 (day 1):** package skeleton; `dataclass`es for Room, Item, Player, GameState.
- **M2 (day 2):** `world.py` — load/validate `world.json` (guard clauses); a starter map.
- **M3 (day 3):** `parser.py` — `match`-based command parsing to typed Command objects + tests.
- **M4 (day 4–5):** `engine.py` — apply commands (move with exit validation, take/drop with inventory checks, use with effects). Pure function `apply(state, cmd) -> state` for testability.
- **M5 (day 6):** `render.py` + `loop.py` — the read/parse/apply/render `while` loop; win/lose checks each turn.
- **M6 (day 7):** transcript logging; `help`; polish unknown-command handling.
- **M7 (day 8–9):** tests to ≥85%, mypy strict, docs, a richer world, README with a sample playthrough.

### Best practices to enforce
- Keep `apply(state, command)` **pure** (returns new/updated state) so game logic is unit-testable without I/O.
- Separate parsing (string → Command) from execution (Command → state change) from rendering (state → text). Three clean stages.
- Every `match` ends with `case _:` (unknown command → helpful message).
- Guard clauses for invalid moves/actions; never crash on bad input.
- World content in data, not code.

### Testing strategy
- Parser: table-driven tests mapping input strings → expected Command objects, including malformed input.
- Engine: given a state + command, assert the resulting state (movement blocked by walls, can't take absent items, inventory limits).
- World loader: valid and invalid `world.json` (missing keys, dangling exits).
- A scripted end-to-end playthrough: feed a command sequence, assert final state / victory.

### Deployment
- Package + install into a clean venv; `questengine play` starts a game.
- Ship `world.json` as package data (`importlib.resources`).
- Optional: TestPyPI publish; optional web version (production project #3 pattern).

### Interview questions this project prepares you for
- "Design a command parser." (Your `match` parser.)
- "How do you make game/business logic testable?" (Pure `apply(state, cmd)`.)
- "How would you exit cleanly from nested logic?" (Return-based dispatch.)
- "How do you handle invalid user input robustly?" (Guards + `case _`.)
- "Separate parsing, logic, and rendering — why?" (Testability, single responsibility.)

### Possible improvements (stretch)
- NPCs with simple state-machine behavior.
- Save/load games (JSON serialization — Module 10).
- A scripting layer so quests are data-defined.
- Combat system (production project #3 pattern).
- Curses/`textual` TUI front-end.
- Undo (keep a stack of prior states).

---

## How to treat these
- Beginner/Intermediate: 30–90 min; drill loop/branch/match fluency.
- Advanced/Production: 1–3 days; Game of Life and the retry engine are strong portfolio pieces.
- **Capstone: ~1.5 weeks.** QuestEngine is fun, demonstrably tests every control-flow construct, and shows clean architecture (parse/logic/render separation) — a great early GitHub project.
