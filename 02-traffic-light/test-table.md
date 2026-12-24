# Test Table - 02 Traffic Light

Fill in the **Actual** and **Pass/Fail** columns from your own simulation runs. Do not copy the expected results.

How to test: write values with the Prepared value column and Ctrl+F7. Use Online > Reset warm before power-up tests. Make sure nothing is forced. `Stop_PB` is TRUE when healthy, so write FALSE to simulate a press.

| # | Test | Steps | Expected | Actual | Pass/Fail |
|---|------|-------|----------|--------|-----------|
| 1 | Out-of-service at power-up | Reset warm, F5 | Yellow flashes, green and red off | Yellow flashes, green and red off | Pass |
| 2 | Start held at power-up | Reset warm, `Start_PB` TRUE, F5, then release | Flashing continues, even after release | Flashing continues, even after release | Pass |
| 3 | Start after release | Press Start after test 2 | Sequence starts at green | Sequence starts at green | Pass |
| 4 | Normal run timing | Start, observe a full cycle | Green 0-7 s, yellow 7-10 s, red 10-20 s, repeat | Green 0-7 s, yellow 7-10 s, red 10-20 s, repeat | Pass |
| 5 | One light at a time | Watch a full cycle | Exactly one light on at any moment, no dark gap | Exactly one light on at any moment, no dark gap | Pass |
| 6 | Several cycles | Run 3 or more cycles | No skipped phase, no drift beyond about one scan | No skipped phase, no drift beyond about one scan | Pass |
| 7 | Stop during green | Stop at about 3 s | Green off at once, yellow flashes | Green off at once, yellow flashes | Pass |
| 8 | Stop during yellow | Stop at about 8 s | Starts flashing | Starts flashing | Pass |
| 9 | Stop during red | Stop at about 15 s | Red off at once, yellow flashes | Red off at once, yellow flashes | Pass |
| 10 | Restart after stop | Stop, wait 10 s, Start | Sequence begins at green | Sequence begins at green | Pass |
| 11 | Stop and Start together | Write both in the same scan | Stop wins, light flashes | Stop wins, light flashes | Pass |
| 12 | Start while running | Press Start mid-cycle | No effect | No effect | Pass |
| 13 | Broken Stop wire | Hold `Stop_PB` FALSE while running | Same as a Stop | Same as a Stop | Pass |
| 14 | Flash timing | Observe while out of service | 1 s on, 1 s off | 1 s on, 1 s off | Pass |
