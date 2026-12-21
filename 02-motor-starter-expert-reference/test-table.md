# Test Table - 02 Motor Starter (expert reference)


| # | Test | Steps | Expected | Actual | Pass/Fail |
|---|------|-------|----------|--------|-----------|
| 1 | Normal start and stop | Press Start, release. Set `Stop_OK` FALSE | Motor latches on, then off | Motor latches on, then off | Pass |
| 2 | E-stop while running | Set `EStop_OK` FALSE | Motor stops at once | Motor stops at once | Pass |
| 3 | Start while E-stop active | `EStop_OK` FALSE, press Start | Motor stays off | Motor stays off | Pass |
| 4 | E-stop restored, Start held | Hold Start, set `EStop_OK` TRUE | Motor stays off until Start is released and pressed again | Motor stays off until Start is released and pressed again | Pass |
| 5 | Overload trip | Run, set `Overload_OK` FALSE | Motor stops, latch set | Motor stops, latch set | Pass |
| 6 | Cause cleared, no Reset | Set `Overload_OK` TRUE | Motor stays blocked | Motor stays blocked | Pass |
| 7 | Reset with overload active | Press Reset | Latch stays (set-dominant) | Latch stays (set-dominant) | Pass |
| 8 | Reset, Start held | Clear overload, hold Start, press Reset | Motor stays off until a new press | Motor stays off until a new press | Pass |
| 9 | Overload and E-stop together | Restore only the E-stop | Motor still blocked | Motor still blocked | Pass |
| 10 | Start held at power-up | Reset warm, `Start_PB` TRUE, then F5 | Motor off, `Start_Armed` FALSE | Motor off, `Start_Armed` FALSE | Pass |
| 11 | Release then press | Release Start, then press | Motor starts on the new press | Motor starts on the new press | Pass |
| 12 | Start released at power-up | Reset warm, F5, press Start | Motor starts on the first press | Motor starts on the first press | Pass |
| 14 | Fault at power-up | Reset warm with `EStop_OK` or `Overload_OK` FALSE, F5 | Motor does not run, not even one scan |  Motor does not run, not even one scan | Pass |