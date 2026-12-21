# Assumptions and Limitations - 01 Motor Starter (my version)

1. **Simulation only.** No physical hardware. Inputs are variables written through prepared values in CODESYS.
2. **Simplified input convention.** All inputs are TRUE when pressed or tripped. On real equipment, Stop, E-stop and overload contacts are wired normally closed, so the input is TRUE when healthy and a broken wire reads as a stop. A hardware version would invert these inputs.
3. **E-stop.** On a real machine, the E-stop would also be wired into a hardwired safety circuit (for example a safety relay) that removes power independently of this program. Here the PLC only monitors it. The idea that releasing an E-stop must not restart a machine by itself follows ISO 13850. This project is not a certified safety function.
4. **No input filtering.** No debounce or stability delay is applied. On real hardware an input filter time and, where appropriate, a short on-delay would be considered.
5. **Stuck-start scope.** The check only covers a Start button that is already TRUE during the first scan. A button that sticks later, during operation, is not detected by this check. In that case the edge detection prevents restarts, and the E-stop covers emergencies.
6. **First-scan flag.** `FirstStart` relies on its initial value, which is applied on download and reset, not necessarily on a plain STOP then RUN. The observed behaviour for each restart type is recorded in the test table. It must never be declared RETAIN or PERSISTENT.
7. **Remote start not covered.** A start command from another PLC or system would need its own handshake, communication check and restart rules.
8. **Single reset button.** One `Reset_IN` clears both latched faults, and only when the cause of each has gone.
9. **Rung order is part of the logic.** Reordering rungs changes behaviour.
10. **Learning project.** Not for use on real machinery.
