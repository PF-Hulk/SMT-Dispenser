# Requirements

Status: **draft 2, not agreed.** The only decision so far is OD-01: glue first, flux later.

- `TBD` means nobody has given a value yet. Do not fill one in from a guess.
- `OD-nn` points to the matching line in [open-decisions.md](open-decisions.md).
- "Shall" is a requirement. "Should" is a goal that can be traded away.
- Phase: **S** = simulator, **P** = single-valve prototype, **L** = unattended in the line.
  A requirement applies from its phase onwards.
- Verified by: **T** test, **M** measurement on the machine, **I** inspection, **R** review.
- Units are mm, mm/s and seconds. Z is positive up.

## 1. Purpose and scope

The machine sits inline between the printer and the pick-and-place machine. It takes a
board from upstream, finds its position, dispenses adhesive at the programmed places, and
hands the board downstream. Flux is a later option (OD-01).

In scope: mechanics, electrical, motion and valve control, vision alignment, operator
software, and board handover with the neighbouring machines.

Not in the prototype: flux. The design shall not rule it out (MAT-05).

Out of scope: TBD (OD-16). Candidates are curing oven, board loader and multi-lane.

### Milestones

| Phase | Done when |
|---|---|
| S | The simulator runs a full board cycle, including faults, and these requirements are agreed. |
| P | One valve dispenses adhesive on a test board within the accuracy and repeatability targets in section 3. |
| L | The machine runs unattended in a real line and meets every target in section 3. |

## 2. Boards and material

| ID | Requirement | Value | Open | Phase | Verified by |
|---|---|---|---|---|---|
| BRD-01 | The machine shall accept boards from the minimum to the maximum length and width. | TBD to TBD mm | OD-05 | P | M |
| BRD-02 | The machine shall accept boards in the given thickness range. | TBD to TBD mm | OD-05 | P | M |
| BRD-03 | The machine shall accept boards up to the given mass. | TBD (unit g) | OD-05 | P | M |
| BRD-04 | The machine shall clear components already on the board. | top TBD mm, bottom TBD mm | OD-05 | P | M |
| BRD-05 | The machine shall hold the board only within the given edge clearance. | TBD mm | OD-05 | P | M |
| BRD-06 | The machine shall dispense correctly on boards up to the given warp. | TBD mm | OD-05, OD-08 | P | M |
| BRD-07 | The machine shall not touch or disturb solder paste already printed on the board. | no contact | | P | I |
| MAT-01 | The machine shall dispense the chosen SMT adhesive. | product TBD | OD-02 | P | T |
| MAT-02 | The machine shall keep the material within its datasheet temperature range. | TBD °C | OD-02 | P | M |
| MAT-03 | The software shall track material lot, expiry and time since opening, and shall not start a board with expired material. | limits TBD | OD-02 | L | T |
| MAT-04 | The machine shall detect low and empty material before it causes a missed dispense. | threshold TBD | OD-02, OD-03 | L | T |
| MAT-05 | The design shall not rule out adding flux later. Known conflicts, such as seals, cleaning, fumes and fire risk, shall be listed at design review. | | OD-17 | P | R |

## 3. Performance targets

These are the numbers that decide whether the project is done. All are open.

| ID | Requirement | Value | Open | Phase | Verified by |
|---|---|---|---|---|---|
| PRF-01 | Placement accuracy: distance from the programmed to the actual dispense centre, relative to the board fiducials. | TBD mm at TBD sigma or Cpk | OD-04 | P | M |
| PRF-02 | Placement repeatability over repeated dispenses at one location. | TBD mm at TBD sigma | OD-04 | P | M |
| PRF-03 | Smallest dot diameter and narrowest line width. | TBD mm | OD-04 | P | M |
| PRF-04 | Deposit size variation (diameter, width, volume or mass). | TBD % | OD-04 | P | M |
| PRF-05 | Cycle time for the reference board, from board available upstream to board available downstream. | TBD s | OD-06 | L | M |
| PRF-06 | Unattended run without operator help. | TBD h or TBD boards | OD-07 | L | M |
| PRF-07 | First-pass yield of dispensed boards. | TBD % | OD-07 | L | M |
| PRF-08 | Changeover time between two recipes. | TBD min | OD-07 | L | M |

PRF-01 to PRF-04 need a measurement method that is itself more accurate than the target
(OD-04). PRF-05 needs an agreed reference board and dispense pattern (OD-06).

## 4. Machine functions

### 4.1 Board handling and line interface

| ID | Requirement | Open | Phase | Verified by |
|---|---|---|---|---|
| LIN-01 | The machine shall exchange boards with both neighbours using the chosen protocol, SMEMA and/or Hermes. | OD-09 | L | T |
| LIN-02 | The simulator shall model both neighbours, including one that is late, stops or withdraws a board. | OD-09 | S | T |
| LIN-03 | The machine shall not signal that it is ready until the conveyor is clear and able to take a board. | | S | T |
| LIN-04 | The machine shall not release a board until downstream signals ready. | | S | T |
| LIN-05 | The machine shall raise a fault if a board does not arrive or leave within a set time. The time is TBD. | OD-09 | S | T |
| LIN-06 | Transport height, direction and fixed-rail side shall match the line. | OD-10 | L | M |
| LIN-07 | The machine shall stop, locate and clamp the board before it dispenses, and shall not move the conveyor while the board is clamped. | | S | T |
| LIN-08 | The machine shall mark a failed or partly dispensed board so that it cannot pass downstream as good. | OD-09, OD-11 | L | T |
| LIN-09 | The machine should have a pass-through mode that moves boards without dispensing. | OD-11 | L | T |

### 4.2 Vision and height

| ID | Requirement | Open | Phase | Verified by |
|---|---|---|---|---|
| VIS-01 | The machine shall locate each board from its fiducials and correct for offset and rotation. | OD-08 | P | M |
| VIS-02 | The machine should also correct for scale and shear when enough fiducials are available. | OD-08 | P | T |
| VIS-03 | If fiducials are not found or do not agree within a set limit, the machine shall not dispense on that board. | OD-08 | S | T |
| VIS-04 | The machine shall measure or control the needle-to-board gap (`gap_mm`) at the dispense position. | OD-08 | P | M |
| VIS-05 | The machine shall calibrate the needle-to-camera offset, and shall require a new calibration after a needle or valve change. | OD-08 | P | M |
| VIS-06 | The machine should inspect deposits for presence, position and size. | OD-08 | L | M |

### 4.3 Motion and dispensing

| ID | Requirement | Open | Phase | Verified by |
|---|---|---|---|---|
| MOT-01 | The machine shall home all axes before any automatic motion. | OD-12 | S | T |
| MOT-02 | The software shall reject a move outside the axis limits before motion starts. The limits are TBD. | OD-12 | S | T |
| MOT-03 | The needle shall be at or above safe Z before any XY travel between dispense locations. | OD-12 | S | T |
| DSP-01 | The machine shall dispense dots and lines. Arcs and area fills are TBD. | OD-04 | S | T |
| DSP-02 | Valve open and close timing shall be synchronised to position by the motion controller or hardware, not by the C++ sequence loop. | OD-03, OD-12 | P | R |
| DSP-03 | The sequence shall compensate for valve open and close delay. Delays come from the recipe or calibration and are never assumed. | OD-03 | S | T |
| DSP-04 | The machine shall purge and clean the nozzle at set intervals and after a set idle time. The intervals are TBD. | OD-02, OD-03 | P | T |
| DSP-05 | The machine should check deposit size or mass on a test area and correct for drift. | OD-04 | L | M |
| DSP-06 | The valve shall be closed whenever the machine is not in a dispense move, a purge or a calibration. | | S | T |

### 4.4 Sequence, faults and recovery

| ID | Requirement | Open | Phase | Verified by |
|---|---|---|---|---|
| SEQ-01 | Every path to Fault shall close the valve and stop all axes. | | S | T |
| SEQ-02 | The machine shall leave Fault only after an operator reset and after the cause has cleared. | | S | T |
| SEQ-03 | After power loss, a safety stop or a fault, the machine shall not restart motion or dispensing by itself. | | S | T |
| SEQ-04 | The machine shall not dispense a second time on a location already dispensed unless the operator chooses to. | OD-11 | S | T |
| SEQ-05 | Every fault shall have a unique code, a plain description and a suggested action. | | S | I |
| SEQ-06 | The core sequence shall not block, sleep or allocate memory inside `update()`. | | S | R |

### 4.5 Recipes, operator software and records

| ID | Requirement | Open | Phase | Verified by |
|---|---|---|---|---|
| RCP-01 | A recipe shall hold board size, fiducials, dispense locations and dispense settings. | | S | T |
| RCP-02 | Recipe files shall give valve times in ms. The software shall convert them to seconds on load. | | S | T |
| RCP-03 | The software shall reject a recipe that has missing, `null` or out-of-range values, and shall say which value is wrong. | | S | T |
| RCP-04 | The software should create dispense locations from CAD or pick-and-place data. | OD-13 | L | T |
| HMI-01 | The operator shall be able to load a recipe, start, stop, reset faults, purge and see the machine state. | OD-13 | P | T |
| HMI-02 | Recipe editing, calibration and manual motion shall need a higher access level than running the machine. | OD-13 | L | T |
| HMI-03 | A light tower or equivalent shall show the machine state from a distance. | OD-13 | L | I |
| REC-01 | The machine shall log each board with time, recipe, result and faults. | OD-14 | L | T |
| REC-02 | The machine should record board ID and material lot, and pass them to the factory system. | OD-09, OD-14 | L | T |

### 4.6 Simulator

| ID | Requirement | Phase | Verified by |
|---|---|---|---|
| SIM-01 | The core sequence shall run unchanged against the simulator and the real machine, through `src/hal/` interfaces. | S | R |
| SIM-02 | Every HAL function shall have a simulated version. | S | R |
| SIM-03 | The simulator shall be able to inject each fault the sequence handles. | S | T |
| SIM-04 | Placeholder values used by the simulator shall be labelled as simulation only and shall not be used as machine values. | S | I |

## 5. Safety

**Draft for review. A qualified person must approve this section and the risk assessment
(OD-15).** The list is not complete until that assessment is done.

| ID | Requirement | Phase | Verified by |
|---|---|---|---|
| SAF-01 | A risk assessment shall be completed and approved before the machine first moves under power. | P | R |
| SAF-02 | E-stop, guard interlocks and pressure release shall be hard-wired and shall work without the software. | P | T, R |
| SAF-03 | Software shall read the status of safety functions. It shall not bypass or delay them, or simulate them on real hardware. | S | R |
| SAF-04 | A safety stop shall remove hazardous motion and release dispense pressure. The stop category and performance level are TBD. | P | T, R |
| SAF-05 | A vertical axis shall not fall when power is removed. | P | T |
| SAF-06 | Electrical, pneumatic and fluid energy shall be capable of being isolated and locked out. | P | I |
| SAF-07 | Fume extraction, fire risk, skin contact and waste handling shall follow the safety data sheet of the chosen material. | P | R |
| SAF-08 | The machine shall meet the laws and standards of the place where it is installed. The list is TBD. | L | R |

## 6. Site and maintenance

| ID | Requirement | Value | Open | Phase | Verified by |
|---|---|---|---|---|---|
| SIT-01 | Electrical supply | TBD | OD-10 | P | I |
| SIT-02 | Compressed air supply and quality | TBD | OD-10 | P | M |
| SIT-03 | Footprint and access sides | TBD mm | OD-10 | L | M |
| SIT-04 | Ambient temperature and humidity range | TBD | OD-10 | L | M |
| SIT-05 | Board and nozzle ESD protection | TBD | OD-10 | P | M |
| MNT-01 | Time to change a nozzle or syringe and return to production | TBD min | OD-07 | L | M |

## 7. Agreement

| Role | Name | Date |
|---|---|---|
| Project owner | TBD | TBD |
| Process owner | TBD | TBD |
| Safety reviewer (section 5) | TBD | TBD |
