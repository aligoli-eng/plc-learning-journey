# 01 - Motor Start/Stop (my version)

A motor starter in Ladder Diagram with momentary Start/Stop buttons, an overload latch with reset, an E-stop interlock, mandatory fresh Start press after any stop condition, and protection against a Start button that is already pressed at power-up.

- **Platform:** CODESYS V3.5.22.60 , CODESYS Control Win V3, Simulation Mode
- **Language:** Ladder Diagram (LD)
- **Author:** aligoli-eng
- **Status:** Logic complete. Test results complete.

## Documents

- [I/O and variable list](io-list.md)
- [Functional description](functional-description.md)
- [Assumptions and limitations](assumptions-and-limitations.md)
- [Test table](test-table.md)

## Screenshots

- `images/ladder.png` - full ladder

## How to run

1. Open the project in CODESYS.
2. Build (F11).
3. Online > Simulation (tick), then Login (Alt+F8), then Start (F5).
4. Write input values with the Prepared value column and Ctrl+F7.
5. For first-scan tests: Online > Reset warm, set `Start_IN` before pressing Start (F5).

## Planned

- v2: small visualization with momentary buttons and status lamps
