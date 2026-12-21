# Assumptions and Limitations - 02 Motor Starter (expert reference)

1. **Simulation only.** No hardware. Inputs are variables. The `_OK` inputs are initialised TRUE only so the simulation starts healthy.
2. **E-stop.** On a real machine the E-stop would also be wired into a hardwired safety circuit that removes power independently of the program. Here the PLC monitors it. Not a certified safety function.
3. **No input filtering.** No debounce or stability delay. Real hardware would use an input filter time and, where suitable, a short on-delay.
4. **`Start_Armed` protects power-up only.** After Start has been released once, it stays TRUE until the program restarts. Later problems are covered by the edge detection and the E-stop.
5. **No visible stuck-button fault.** A Start held at power-up simply blocks starting. A lamp or message could be driven by "`Start_PB` TRUE and `Start_Armed` FALSE".
6. **Known gap: Reset and Start in the same scan.** Clearing the latch and a fresh Start edge in the same scan can start the motor. It is very unlikely with a person pressing buttons. Accepted for this project. A fix would be to require Reset to be released before a start is accepted.
7. **Initial values.** `Start_Armed` starts FALSE on download and reset. Behaviour after a plain STOP then RUN must be checked and recorded.
8. **Library check.** `R_TRIG` and `SR` come from the standard library. Confirm the library is present and the `SR` pin names and set-dominance in the CODESYS version used.
9. **Remote start not covered.** A start from another PLC needs its own handshake and restart rules.
10. **Learning project.** Not for use on real machinery.
