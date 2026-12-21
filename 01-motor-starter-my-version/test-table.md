# Test Table - 01 Motor Starter (my version)


| # | Test | Steps | Expected | Actual | Pass/Fail |
|---|------|-------|----------|--------|-----------|
| 1 | Normal start and stop | Press Start, release. Press Stop | Motor latches on, then off | Motor latches on, then off | Pass |
| 2 | E-stop while running | Run, press E-stop | Motor stops at once | Motor stops at once | Pass |
| 3 | Start while E-stop held | Hold E-stop, press Start | Motor stays off | Motor stays off | Pass |
| 4 | E-stop released, Start held | Hold Start, release E-stop | Motor stays off until Start is released and pressed again | Motor stays off until Start is released and pressed again | Pass |
| 5 | Overload while running | Run, set overload | Motor stops, `Overload_MEM` set | Motor stops, `Overload_MEM` set | Pass |
| 6 | Reset with overload still active | Press Reset | Fault stays | Fault stays | Pass |
| 7 | Reset, Start held | Clear overload, hold Start, press Reset | Motor stays off until a new press | Motor stays off until a new press | Pass |
| 8 | Overload and E-stop together | Release only the E-stop | Motor still blocked by overload | Motor still blocked by overload | Pass |
| 9 | E-stop and Reset together | Press both | Nothing changes, motor blocked | Nothing changes, motor blocked | Pass |
| 10 | Start held at power-up | Reset warm, set `Start_IN` TRUE, then F5 | Motor off, `Stuck_MEM` TRUE | Motor off, `Stuck_MEM` TRUE | Pass |
| 11 | Reset with Start still held | Press Reset | `Stuck_MEM` stays | `Stuck_MEM` stays | Pass |
| 12 | Release Start, then Reset | Release Start, press Reset | `Stuck_MEM` clears, motor stays off until a new press | `Stuck_MEM` clears, motor stays off until a new press | Pass |
| 13 | Reset and Start same scan | Write both together | Motor stays off | Motor stays off | Pass |
| 14 | Fault at power-up | Reset warm with E-stop or overload active, F5 | Motor does not run, not even one scan | Motor does not run, not even one scan | Pass |
