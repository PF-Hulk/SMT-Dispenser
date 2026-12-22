# SMT Inline Glue/Flux Dispenser

Control software for an inline machine that dispenses SMT adhesive or flux onto PCBs
between a printer and a pick-and-place machine.

Status: early concept. Controller, valve, vision and line protocol are NOT chosen.
Check `docs/open-decisions.md` before assuming any of them.

## Layout
- `src/hal/`   hardware interfaces only. No vendor headers here.
- `src/core/`  machine sequence and dispense maths. Depends on `hal` only.
- `src/sim/`   simulated machine. Every new HAL function needs a simulated version.
- `tests/`     run against the simulator.
- `recipes/`   recipe schema and examples.
- `docs/`      requirements, architecture, I/O list, axis table, safety.
- `hardware/`  mechanical, electrical and PCB design files.

## Build and test
Run from a "Developer PowerShell for VS" window:

    cmake --preset sim
    cmake --build --preset sim
    ctest --preset sim

After any change in `src/` or `recipes/`, run all three and report the result.

## Units and frames
- mm, mm/s, seconds in code. Put the unit in the name: `gap_mm`, `openDelay_s`.
- Recipe files use ms for valve times, because operators think in ms. Convert on load.
- Z is positive up. Raising the needle increases Z.
- Frames (machine, board, needle, camera) are defined in `docs/architecture.md`.

## Rules
- Never invent process values, axis limits, delays or datasheet numbers. Write `TBD`
  or `null`, and add a line to `docs/open-decisions.md`.
- `src/core/` must not block, sleep or allocate inside `update()`.
- Any path to Fault must close the valve and stop all axes.
- Valve on/off timing on the real machine belongs in the motion controller or
  hardware, not in the C++ sequence loop.
- Safety functions (E-stop, guards, pressure release) are hard-wired. Software reads
  their status and never bypasses, delays or simulates them on real hardware.
- Do not connect to, download to or move the real machine. A person does that.
- Add or update a test with every behaviour change.
