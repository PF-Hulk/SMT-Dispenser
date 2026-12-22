# Open decisions

One item is decided: OD-01. When another is, fill in the decision, who made it and
the date, then update [requirements.md](requirements.md).

"Blocks" shows the first phase that cannot finish without it:
**S** simulator, **P** single-valve prototype, **L** in the line.

## Decide first

These shape most of the rest. OD-01 is done; four remain.

| ID | Question | Why it matters | Blocks | Decision |
|---|---|---|---|---|
| OD-01 | Glue, flux or both? | Sets the material, valve, cleaning, fume and fire needs. "Both" may mean two valves or a changeover. | P | **Glue first, flux later.** Chris, 2026-12-22 |
| OD-04 | What accuracy, repeatability, dot size and deposit variation are needed, and how will they be measured? | Sets the mechanics, vision and valve, and most of the cost. | P | TBD |
| OD-05 | What is the board range: length, width, thickness, mass, component height, edge clearance and warp? | Sets the axis travel, conveyor and clamping. | P | TBD |
| OD-06 | What cycle time is needed, on which reference board and with how many dots or lines? | Decides contact needle or jetting, and the axis speeds. | L | TBD |
| OD-09 | SMEMA, Hermes or both, and what do the two neighbouring machines support? Which handover timeouts apply? | Sets the I/O list and the handover part of the simulator. | L | TBD |

## Decide next

| ID | Question | Depends on | Blocks | Decision |
|---|---|---|---|---|
| OD-02 | Which exact adhesive and package? What are its storage, working temperature, pot life and purge needs? | OD-01 | P | TBD |
| OD-03 | Which valve type and model: time-pressure, auger, piston, progressive cavity or jet? What are its open and close delays? | OD-01, OD-02, OD-04, OD-06 | P | TBD |
| OD-08 | Which camera, lighting and height sensing? What are the fiducial limits, and is deposit inspection needed? | OD-04, OD-05 | P | TBD |
| OD-12 | Which motion controller, drives and axis layout? What are the axis limits, speeds and safe Z? | OD-03, OD-04, OD-05, OD-06 | P | TBD |
| OD-15 | Who is the qualified safety reviewer? Which laws and standards apply, and which stop category and performance level? | Install location | P | TBD |
| OD-07 | What are the targets for unattended run time, yield, changeover and nozzle change time? | OD-06 | L | TBD |
| OD-10 | What are the line's transport height, direction, fixed rail, floor space, power, air, climate and ESD rules? | Line survey | P | TBD |
| OD-11 | What happens to a failed or partly dispensed board: hold, rework or pass with a fail flag? Is pass-through mode needed? | OD-09 | S | TBD |
| OD-13 | Which operator interface, languages, access levels and CAD import formats? | OD-12 | P | TBD |
| OD-14 | What data must be kept or sent to a factory system, and for how long? | OD-09 | L | TBD |
| OD-16 | What is out of scope? Confirm curing oven, board loader and multi-lane. | | S | TBD |
| OD-17 | When is flux added, which flux, and is it a second valve or a changeover? | OD-02, OD-03 | after P | TBD |

## Notes

- SMEMA is IPC-SMEMA-9851. Hermes is IPC-HERMES-9852; version 1.7 (June 2026) was the
  newest found on 2026-12-22. Take interface values from the standards themselves.
- The simulator can go ahead on most items while these are open, using values labelled as
  simulation only (SIM-04).
