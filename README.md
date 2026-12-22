# SMT Inline Glue/Flux Dispenser

Starter project: a simulated dispenser, tests, document templates and Claude Code setup.
It does not control real hardware yet.

## First-time setup (Windows)

1. Install the tools in PowerShell:

       winget install Git.Git Kitware.CMake Ninja-build.Ninja LLVM.LLVM

   LLVM includes `clangd`, which the clangd-lsp plugin needs.

2. Install Visual Studio or its Build Tools with "Desktop development with C++".

3. Open "Developer PowerShell for VS", then:

       cd "C:\SMT Dispenser"
       git init
       cmake --preset sim
       cmake --build --preset sim
       ctest --preset sim
       .\build\sim\dispenser_sim.exe

4. Start Claude Code from that same window with `claude`, and accept the trust prompt.
   Use version 2.1.295 or later (`claude --version`); older versions ignore part of the guard.
   Run `/hooks` and check that the PreToolUse guard is listed.

## Check the machine guard

In Claude Code, ask: "Run: echo openocd". It should be blocked.

The guard is a pattern check that catches mistakes. It is not a security boundary.
Keep this PC off the machine network while Claude is running.

## What to fill in first

1. `docs/open-decisions.md`: controller, valve, material, line protocol
2. `docs/requirements.md`
3. `docs/axis-table.csv` and `docs/io-list.csv`
4. Machine addresses in `.claude/hooks/guard-machine.ps1`
