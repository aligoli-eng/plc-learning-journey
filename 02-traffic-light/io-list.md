# I/O and Variable List - 02 Traffic Light

No physical I/O mapping. In simulation the inputs are variables written with prepared values.

## Inputs

| Name | Type | Description | Device | Active state | Initial value |
|------|------|-------------|--------|--------------|---------------|
| `Start_PB` | BOOL | Start push button | Momentary, normally open | TRUE = pressed | FALSE |
| `Stop_PB` | BOOL | Stop push button | Momentary, normally closed | **TRUE = healthy, FALSE = pressed or wire broken** | TRUE |

The name `Stop_PB` does not show its polarity. It is wired like a real normally closed stop circuit, so a broken wire reads as a stop. In simulation, write FALSE to simulate a press.

## Outputs

| Name | Type | Description | Active state |
|------|------|-------------|--------------|
| `Green` | BOOL | Green lamp | TRUE = on |
| `Yellow` | BOOL | Yellow lamp (steady in run mode, flashing out of service) | TRUE = on |
| `Red` | BOOL | Red lamp | TRUE = on |

## Settings (constants)

| Name | Type | Value | Meaning |
|------|------|-------|---------|
| `Main_Time_PT` | TIME | T#20S | Length of the full run cycle |
| `Time_Green_End` | TIME | T#7S | Green ends when elapsed cycle time reaches this |
| `Time_Red_Start` | TIME | T#10S | Red starts when elapsed cycle time exceeds this |
| `Time_Flash_ON` | TIME | T#1S | Yellow is on for this long in each flash cycle |
| `Blinking_Cycle_Duration` | TIME | T#2S | Length of one flash cycle (on + off) |

Constraint: `Time_Green_End` < `Time_Red_Start` < `Main_Time_PT`, and `Time_Flash_ON` < `Blinking_Cycle_Duration`. See [assumptions](assumptions-and-limitations.md).

## Internal variables

| Name | Type | Description | Initial value |
|------|------|-------------|---------------|
| `Start_TRIG` | R_TRIG | Rising-edge detector on `Start_PB` | - |
| `Start_Armed` | BOOL | TRUE once `Start_PB` has been seen released since the program started. Set only. Must not be RETAIN or PERSISTENT | FALSE |
| `Latch` | RS | Reset-dominant run latch. `Latch.Q1` = TRUE means the sequence is running | - |
| `Timer_Main` | TON | Self-resetting cycle timer, runs only while `Latch.Q1` is TRUE | - |
| `Main_Time_ET` | TIME | Elapsed time of `Timer_Main` | 0 |
| `Timer_Blinking` | TON | Self-resetting flash timer, runs only while `Latch.Q1` is FALSE | - |
| `Blinking_Cycle_ET` | TIME | Elapsed time of `Timer_Blinking` | 0 |
