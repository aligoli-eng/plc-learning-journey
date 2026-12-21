# Functional Description - 01 Motor Starter (my version)

## Purpose

Start and stop a motor with momentary push buttons. The motor must stop on a Stop, an E-stop, or an overload, and must never restart by itself: after any stop condition, a new Start press is required.

## Operating rules

1. **Start.** A rising edge on `Start_IN` starts the motor if Stop and E-stop are not active and neither `Overload_MEM` nor `Stuck_MEM` is set. The motor seals itself in through its own contact.
2. **Stop.** `Stop_IN` drops the motor out while it is pressed.
3. **E-stop.** `EStop_IN` drops the motor out and blocks it for as long as it is pressed. It is not latched in software. Releasing it does not restart the motor, because a new Start edge is required.
4. **Overload.** `Overload_IN` sets `Overload_MEM`, which stops the motor and stays set after the cause clears. `Reset_IN` clears it only when `Overload_IN` is FALSE. A new Start press is then required.
5. **Stuck start at power-up.** If `Start_IN` is already TRUE during the first scan after download or reset, `Stuck_MEM` latches and blocks the motor. `Reset_IN` clears it only when `Start_IN` has been released. A new Start press is then required.
6. **Reset and Start together.** Reset rungs are solved after the motor rung, so if Reset and a Start press arrive in the same scan, the motor rung still sees the fault and the Start edge is lost. The operator must press Start again.

## Scan order

Faults are set above the motor rung so the motor always acts on the current scan's state. Faults are cleared below it. A clear that takes effect one scan late errs on the safe side.

## Ladder rungs (top to bottom)

| # | Title | Function |
|---|-------|----------|
| 1 | StuckFailSafe | `(FirstStart AND Start_IN) OR Stuck_MEM` sets `Stuck_MEM` |
| 2 | StartDetection | `Start_IN` into `R_TRIG` instance `Start_Edge` |
| 3 | OverloadLatch | `Overload_IN OR Overload_MEM` sets `Overload_MEM` |
| 4 | MotorFunction | `(Start_Edge.Q OR Motor) AND NOT Stop_IN AND NOT EStop_IN AND NOT Overload_MEM AND NOT Stuck_MEM` drives `Motor` |
| 5 | FirstStartReset | `FirstStart` resets itself (cleared after the rungs that use it) |
| 6 | OverloadReset | `Reset_IN AND NOT Overload_IN` resets `Overload_MEM` |
| 7 | StuckReset | `Reset_IN AND NOT Start_IN` resets `Stuck_MEM` |

## Variable write notes

`Overload_MEM` and `Stuck_MEM` are each written in two rungs (a latch and a reset). The result is well defined because of the rung order above, so the order must not be changed without re-testing.
