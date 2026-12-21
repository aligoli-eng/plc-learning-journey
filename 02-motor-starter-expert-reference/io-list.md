# I/O and Variable List - 02 Motor Starter (expert reference)

No physical I/O mapping. In simulation the inputs are variables written with prepared values.

## Inputs

| Name | Type | Description | Device | Active state | Initial value |
|------|------|-------------|--------|--------------|---------------|
| `Start_PB` | BOOL | Start push button | Momentary, normally open | TRUE = pressed | FALSE |
| `Reset_PB` | BOOL | Fault reset push button | Momentary, normally open | TRUE = pressed | FALSE |
| `Stop_OK` | BOOL | Stop button circuit | Momentary, normally closed | TRUE = healthy, FALSE = pressed or wire broken | TRUE (simulation only) |
| `EStop_OK` | BOOL | Emergency stop circuit | Latching mushroom, normally closed | TRUE = healthy, FALSE = pressed or wire broken | TRUE (simulation only) |
| `Overload_OK` | BOOL | Overload relay contact | Thermal relay, normally closed | TRUE = healthy, FALSE = tripped or wire broken | TRUE (simulation only) |

The `:= TRUE` initial values only exist so the simulation starts in a healthy state. On real hardware these come from the terminals. In simulation, write FALSE to a `_OK` input to simulate a trip or press.

## Outputs

| Name | Type | Description | Active state |
|------|------|-------------|--------------|
| `Motor` | BOOL | Motor contactor command | TRUE = run |

## Internal variables

| Name | Type | Description | Initial value |
|------|------|-------------|---------------|
| `Start_Edge` | R_TRIG | Rising-edge detector on `Start_PB` | - |
| `Start_Armed` | BOOL | TRUE once `Start_PB` has been seen released since the program started. Set only, never reset. Must not be RETAIN or PERSISTENT | FALSE |
| `Overload_Latch` | SR | Set-dominant latch. `Q1` is the stored overload fault | - |
