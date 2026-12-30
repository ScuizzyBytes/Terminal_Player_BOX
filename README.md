# TTY-STEAVE // RAW TERMINAL ENGINE

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20POSIX-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active%20Prototype-00F5D4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-9B5DE5?style=for-the-badge)

> Zero-bloat, non-blocking C++ terminal engine built directly on POSIX TTY mechanics. No ncurses, no external runtimes, no `system("clear")` flicker.

## The Vision

**TTY-STEAVE** exists to strip terminal rendering down to raw metal: direct `termios` control, non-blocking `fcntl` I/O, and single-buffer ANSI frame composition. Every frame is a deliberate syscall contract designed for deterministic input and clean hardware teardown.

## Architecture & Tech Stack

- **RAII TTY Guard (`TerminalRawMode`)**: Snapshots hardware state via `tcgetattr`, disables `ICANON` and `ECHO`, toggles `O_NONBLOCK`, hides the cursor (`\033[?25l`), and restores everything on destruction.
- **Non-Blocking Input Loop**: Polls `STDIN_FILENO` with `read()` in a non-blocking frame loop without stalling rendering.
- **Frame Compositor (`world`)**: Pre-reserves a `std::string` buffer, resets cursor/screen with `\033[H\033[J`, builds borders and character coordinates (`steave_x`), and flushes once.

```text
  [Keyboard / TTY fd 0]
           │
           ▼
  fcntl (O_NONBLOCK) + read()
           │
           ▼
  Input & Clamp (A / D / Q) ──► steave_x
           │
           ▼
  world() Frame Buffer (\033[H\033[J + ANSI)
           │
           ▼
  std::cout << frame << flush ──► [Terminal Display]
           │
           └── ~TerminalRawMode() restores termios, flags & cursor
