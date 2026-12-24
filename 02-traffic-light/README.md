# 02 - Traffic Light (single direction)

A single-direction traffic light in Ladder Diagram. When running, it cycles green, yellow, red from one cycle timer. When out of service (at power-up or after Stop), it flashes yellow. A fresh Start press is always required to begin running.

- **Platform:** CODESYS V3.5.22.60, CODESYS Control Win V3, Simulation Mode
- **Language:** Ladder Diagram (LD)
- **Author:** me. The design is mine, developed with review feedback from Claude (Anthropic's AI assistant), which suggested the `Start_Armed` approach for start-up protection. Documentation drafted with Claude's help and edited by me.
- **Status:** logic complete and tested in simulation. Actual results: see the test table.

## Documents

- [I/O and variable list](io-list.md)
- [Functional description](functional-description.md)
- [Assumptions and limitations](assumptions-and-limitations.md)
- [Test table](test-table.md)

## Timing at a glance

| State | Light | Time |
|-------|-------|------|
| Running | Green | 0 to 7 s |
| Running | Yellow | 7 to 10 s |
| Running | Red | 10 to 20 s, then the cycle repeats |
| Out of service | Yellow flashing | 1 s on, 1 s off |

## Screenshots

- `images/ladder1.png` - Rungs 1 to 5
- `images/ladder2.png` - Rungs 6 and 7

## How to run

1. Open the project in CODESYS and build (F11).
2. Online > Simulation (tick), then Login (Alt+F8), then Start (F5).
3. The light flashes yellow. Write TRUE then FALSE to `Start_PB` to start the sequence.
4. Write FALSE to `Stop_PB` to stop. `Stop_PB` is TRUE when healthy.
5. For power-up tests: Online > Reset warm before starting the application.

## What I learned

- Self-resetting TON timers as a pulse and cycle generator
- Deriving all phases from one elapsed time
- One writer per output: combine conditions in one rung instead of using two coils
- A run latch that owns the machine state, with Stop winning over Start
- Choosing a fail-safe default state (flashing yellow, not dark)
