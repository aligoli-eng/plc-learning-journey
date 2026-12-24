# Functional Description - 02 Traffic Light

## Purpose

Show a repeating green, yellow, red sequence for one traffic direction. When the sequence is not running, the light flashes yellow, so the signal is never dark.

## States

| State | Condition | Lights |
|-------|-----------|--------|
| Out of service | `Latch.Q1` FALSE (power-up, after Stop) | Yellow flashing, green and red off |
| Running | `Latch.Q1` TRUE | One light at a time, from the cycle timer |

## Operating rules

1. **Power-up.** The latch is off, so the light flashes yellow.
2. **Start.** A rising edge on `Start_PB` sets the latch, but only if `Start_Armed` is TRUE. The sequence always begins at green.
3. **Start held at power-up.** `Start_Armed` stays FALSE until `Start_PB` has been released at least once, so the sequence cannot begin until the operator releases Start and presses it again.
4. **Run sequence.** While running, `Timer_Main` counts from 0 to 20 s and restarts itself. The lights depend on its elapsed time:
   - Green while elapsed time is below 7 s
   - Red while elapsed time is above 10 s
   - Yellow otherwise (7 s to 10 s)
5. **Stop.** `Stop_PB` going FALSE resets the latch. The cycle timer returns to 0, green and red switch off at once, and the light flashes yellow. A broken Stop wire has the same effect.
6. **Stop wins.** If Start and Stop arrive in the same scan, the reset-dominant latch stays off.
7. **Restart.** After a stop, a new Start press begins again at green. The sequence never resumes mid-cycle.
8. **Start while running.** No effect.
9. **Flashing.** While out of service, `Timer_Blinking` runs a 2 s cycle. Yellow is on for the first 1 s and off for the second.

## Scan order

1. Edge detection, then `Start_Armed`
2. Latch (so every later rung sees the current run state)
3. Cycle timer and flash timer
4. Green and Red
5. Yellow (after Green and Red, because it reads them)

Reordering these rungs changes behaviour and requires re-testing.

## Ladder rungs (top to bottom)

| # | Function |
|---|----------|
| 1 | `Start_PB` into `R_TRIG` instance `Start_TRIG` |
| 2 | Normally closed `Start_PB` sets `Start_Armed` |
| 3 | `RS` latch: SET = `Start_TRIG.Q AND Start_Armed`, RESET1 = Stop pressed (`NOT Stop_PB`) |
| 4 | `Timer_Main` (TON): IN = `NOT Timer_Main.Q AND Latch.Q1`, PT = `Main_Time_PT` |
| 5 | `Timer_Blinking` (TON): IN = `NOT Timer_Blinking.Q AND NOT Latch.Q1`, PT = `Blinking_Cycle_Duration` |
| 6 | `Latch.Q1` enables: Green = `Main_Time_ET < Time_Green_End`, Red = `Main_Time_ET > Time_Red_Start` |
| 7 | Yellow = `(Latch.Q1 AND NOT Red AND NOT Green) OR (NOT Latch.Q1 AND Blinking_Cycle_ET < Time_Flash_ON)` |

## Design notes

- **One writer per output.** Yellow has a single coil, with both its conditions in one rung.
- **Self-resetting timers.** Each TON feeds the inverse of its own `Q` back into `IN`, so `Q` pulses for one scan at the end of each cycle and the timer restarts. A TON also resets to 0 whenever its `IN` goes FALSE, which is why Stop restarts the sequence from green.
