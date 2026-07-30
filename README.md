# BrickGame — Tetris

A terminal implementation of the classic **Tetris** in C, built as a reusable game-logic
library plus an ncurses command-line interface.

## Overview

The project is split into two independent layers:

- **Game logic library** — all of the game state and rules live in a backend that is
  driven by a finite state machine (FSM). It exposes a small, GUI-agnostic API so the
  same logic can be reused behind any front end.
- **CLI front end** — an ncurses terminal interface that renders the 10 × 20 playing
  field and the info panel (score, high score, level and next piece), and forwards user
  input to the library.

Keeping logic and presentation separate mirrors how the original BrickGame consoles
worked and makes it easy to attach a different GUI later.

## Features

- Seven standard tetromino shapes with rotation and collision handling
- Finite-state-machine game loop (spawn → move/rotate → lock → clear lines → repeat)
- Line clearing with scoring
- Level and speed progression as the score grows
- Persistent high score saved between sessions (`saves.txt`)
- Pause and game-over screens
- Keyboard controls for move, rotate, drop and pause

## Project structure

```
Tetrix/
├── src/
│   ├── brick_game/tetris/       # game logic
│   │   ├── backend.c / .h       # game state and rules
│   │   ├── fsm.c / .h           # finite state machine
│   │   └── tetris.c / .h
│   ├── gui/cli/                 # ncurses front end
│   │   ├── frontend.c / .h
│   │   ├── game_over.txt
│   │   ├── new_lvl.txt
│   │   └── pause.txt
│   ├── tests/                   # unit tests (Check framework)
│   ├── saves.txt                # high-score storage
│   └── Makefile
├── CMakeLists.txt
└── LICENSE
```

## Build & run

The build requires the **ncurses** library. All commands are run from the `src`
directory:

```bash
cd src
make install     # build the game into ../my_tetris/tetris
../my_tetris/tetris   # run it
```

Other useful targets:

```bash
make test         # build and run the unit tests
make gcov_report  # run tests and produce a coverage report
make dvi          # generate documentation (Doxygen)
make dist         # create a source distribution archive
make uninstall    # remove the installed binary
make clean        # remove build artifacts
```

If ncurses is not installed, the Makefile provides `make brew` (macOS) and `make apt`
(Debian/Ubuntu) helpers to install the dependencies.

## Tech stack

- **Language:** C (C11)
- **UI:** ncurses
- **Build:** GNU Make (CMake project file also provided)
- **Tests:** [Check](https://libcheck.github.io/check/) unit-testing framework
- **Docs:** Doxygen
