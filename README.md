# csma-cd-simulator

A small **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** teaching simulator written in **C**.

## What it is

A single-file C program that simulates two nodes (**Node A** and **Node B**) sharing one communication channel:

1. A node announces it wants to send a frame. If the channel is **busy** (`channel == 1`), it prints `Channel is BUSY. Waiting...` and waits 1 second.
2. When the channel is **free**, the node starts transmitting and marks the channel busy.
3. A **collision** is simulated with probability **1/5** (`rand() % 5 == 0`). On collision:
   - a **JAM** signal is "sent",
   - the channel is released,
   - the node applies a **random backoff** of 0–2 seconds,
   - the node **retries** transmission (in a loop — no recursion).
4. With no collision, transmission succeeds (`Transmission SUCCESSFUL.`) and the channel is released.

Randomness is seeded once at startup with `srand(time(NULL))`, so output differs between runs. This is a demo/teaching program: it prints events to stdout and uses real `sleep()`s; it has no networking or CLI options. In the current `main`, Node A completes its transmission before Node B starts, so the "channel busy" branch is not triggered in practice.

## Requirements

- A C compiler (**gcc**, **clang**, or any C99+ conforming compiler).
- POSIX `sleep()` from `<unistd.h>` — Linux/macOS, or **WSL** / **MinGW** on Windows. (MSVC is not supported as-is because `<unistd.h>` is unavailable.)
- No build system, no third-party libraries, nothing to download.

## Build

```sh
gcc code.c -o csma-cd-simulator        # with gcc
clang code.c -o csma-cd-simulator      # with clang
```

The source file is `code.c`. (If your checkout has the source as a file literally named `code` without an extension, use `gcc -x c code -o csma-cd-simulator`.)

## Run

```sh
./csma-cd-simulator
```

On Windows/MinGW run `csma-cd-simulator.exe`; inside WSL run `./csma-cd-simulator`. Runtime is a few seconds because of the `sleep()` calls.

Output goes to stdout and **varies between runs** (random collisions). On a run with no collisions you will see, for each node, `<name> wants to send a frame.`, `<name>: Channel is FREE. Starting transmission...`, `<name>: Transmission SUCCESSFUL.`. If a collision occurs for a node you will see `COLLISION detected!`, `Sending JAM signal...`, `Backing off for N seconds.`, then the node retries.

## Source layout

- `code.c` — the entire simulator (single file; `main` sends Node A, then Node B).
- `cscd_NEW DOC (1).docx` — supplemental document included in the repo. It is a **DBMS lab project report on a separate "Traffic Management System" SQL/Oracle project**, not documentation for this simulator, and it is not needed to build or run anything here.
- `README.md` — this file.
