# Assumptions and Limitations - 02 Traffic Light

1. **Simulation only.** No hardware. Inputs are variables written with prepared values. Tested with CODESYS V3.5.22.60.
2. **No emergency stop.** A signal that goes dark is a worse failure than one that is stopped. Emergencies are assumed to be handled by a hardwired power cut. Stop sends the light to flashing yellow, not to dark.
3. **Flashing yellow is the out-of-service state.** It is shown at power-up and after Stop.
4. **Operator start at power-up.** A real signal would normally restart itself after a power cut, often through a defined safe start-up sequence. Requiring a Start press is a learning simplification that reuses the "fresh press" rules from the motor starter.
5. **No independent monitor.** Real installations normally add a hardware conflict monitor that forces a safe flashing state if the controller misbehaves, independent of the program. This project has none.
6. **Stop wiring.** `Stop_PB` is modelled as a normally closed circuit (TRUE = healthy), so a cut wire reads as a stop and the light flashes.
7. **Constraints on the settings.** The values must satisfy `Time_Green_End` < `Time_Red_Start` < `Main_Time_PT`, and `Time_Flash_ON` < `Blinking_Cycle_Duration`. They are not checked by the program. If violated:
   - Green end later than red start: green and red can be on together
   - Red start at or after the cycle length: red never appears
   - Green end equal to red start: there is no yellow phase
   - Flash on-time at or above the flash cycle: yellow stays on while out of service
8. **Timing accuracy.** Timers act at scan boundaries, so each cycle is slightly longer than 20 s by about one scan. Simulation on a PC is not real-time, so jitter is larger than on a real PLC. The scan interval used is recorded in the test table.
9. **Platform behaviour relied on.** A comparison block with its enable input FALSE outputs FALSE in CODESYS V3.5.22.60. This was tested. Other platforms may behave differently.
10. **`Start_Armed` is not retained.** It must not be declared RETAIN or PERSISTENT, otherwise the power-up protection would be lost after a restart.
11. **One direction only.** No second direction, pedestrian phase, vehicle detection or all-red clearance time.
12. **Learning project.** Not for use on real traffic control equipment.
