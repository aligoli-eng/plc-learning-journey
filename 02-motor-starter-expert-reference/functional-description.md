# Functional Description - 02 Motor Starter (expert reference)

## Purpose

Same as project 01: start and stop a motor with momentary buttons, stop on Stop, E-stop or overload, and never restart without a deliberate new Start press.

## Design principles

1. **Fail-safe inputs.** Stop, E-stop and overload are wired normally closed, so the input is TRUE when healthy. A broken wire reads as a stop, and the program uses plain contacts on them.
2. **One place decides the motor.** Everything that can stop the motor appears in the motor rung.
3. **Edge-triggered start.** The motor starts only on a rising edge of Start, so a held or stuck Start can never restart it.
4. **Start_Armed.** The start path is enabled only after Start has been seen released at least once since the program started. This handles a Start that is already pressed at power-up without a fault state.
5. **Set-dominant overload latch.** An `SR` block gives the set input priority, so a fault that is still present cannot be cleared by Reset, even in the same scan.

## Operating rules

1. **Start.** A rising edge on `Start_PB` starts the motor if `Start_Armed` is TRUE, Stop, E-stop and overload circuits are healthy, and the overload latch is not set. The motor seals in through its own contact.
2. **Stop / E-stop.** If `Stop_OK` or `EStop_OK` goes FALSE, the motor drops out and stays blocked while it is FALSE. Restoring the circuit does not restart the motor.
3. **Overload.** `Overload_OK` FALSE sets the latch. The fault remains after the cause clears. `Reset_PB` releases the latch only when `Overload_OK` is TRUE again. A new Start press is then required.
4. **Start held at power-up.** `Start_Armed` stays FALSE until `Start_PB` is released. No start is possible before that. No fault is raised.
5. **Reset and Start in the same scan.** The latch rung sits above the motor rung, so clearing the latch and a fresh Start edge in the same scan can start the motor. See [limitations](assumptions-and-limitations.md).

## Ladder

```
Rung 1  StartEdge:
  [Start_PB]----[R_TRIG Start_Edge: CLK -> Q]

Rung 2  StartArmed (seen released at least once):
  [/Start_PB]---------------------------------( S ) Start_Armed

Rung 3  OverloadLatch (set-dominant):
  [/Overload_OK]----> SET1  [SR Overload_Latch]  Q1 ->
  [Reset_PB]--------> RESET

Rung 4  MotorFunction:
  [Start_Edge.Q]--[Start_Armed]--+--[Stop_OK]--[EStop_OK]--[/Overload_Latch.Q1]--( Motor )
  [Motor]------------------------+
```

`/` means a normally closed (negated) contact. In rung 4 the first branch is `Start_Edge.Q` in series with `Start_Armed`, in parallel with `Motor` (the seal-in), and the group continues into the three series contacts. Check the exact `SR` pin names (`SET1`, `RESET`, `Q1`) in the CODESYS library.

## Start_Armed trace

| Situation | Scan 1 | Later |
|-----------|--------|-------|
| Start released at power-up | `Start_Armed` becomes TRUE | First press starts the motor |
| Start already pressed at power-up | `Start_Edge.Q` pulses, `Start_Armed` FALSE, motor blocked | Release sets `Start_Armed`, the next press starts the motor |
