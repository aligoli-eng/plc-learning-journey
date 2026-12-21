# I/O and Variable List - 01 Motor Starter (my version)

There is no physical I/O mapping. In simulation the inputs are ordinary variables written with prepared values, so no hardware addresses are assigned.

## Inputs

| Name | Type | Description | Device | Active state (this project) |
|------|------|-------------|--------|------------------------------|
| `Start_IN` | BOOL | Start push button | Momentary, normally open | TRUE = pressed |
| `Stop_IN` | BOOL | Stop push button | Momentary | TRUE = pressed |
| `EStop_IN` | BOOL | Emergency stop | Latching mushroom button | TRUE = pressed |
| `Overload_IN` | BOOL | Overload relay trip signal | Thermal overload relay | TRUE = tripped |
| `Reset_IN` | BOOL | Fault reset push button | Momentary, normally open | TRUE = pressed |

Note: on real hardware, Stop, E-stop and overload contacts are wired normally closed so the input is TRUE when healthy. See [assumptions](assumptions-and-limitations.md).

## Outputs

| Name | Type | Description | Active state |
|------|------|-------------|--------------|
| `Motor` | BOOL | Motor contactor command | TRUE = run |

## Internal variables

| Name | Type | Description | Initial value |
|------|------|-------------|---------------|
| `Start_Edge` | R_TRIG | Rising-edge detector on `Start_IN`. `Start_Edge.Q` is TRUE for one scan per press | - |
| `Overload_MEM` | BOOL | Latched overload fault | FALSE |
| `Stuck_MEM` | BOOL | Latched stuck-start fault (`Start_IN` already TRUE in the first scan) | FALSE |
| `FirstStart` | BOOL | TRUE only during the first scan after download or reset. Cleared by the second-to-last block of the program. Must not be RETAIN or PERSISTENT | TRUE |
