# PLC Learning Journey

I'm an electrical engineering graduate in Konya, Türkiye, teaching myself PLC programming with free tools so I can work in industrial automation. This repository documents what I build, what I get wrong, and what I learn.

**Tools:** CODESYS (free IDE, soft PLC in simulation mode), Ladder Diagram (IEC 61131-3). No physical hardware yet.

## Projects

| # | Project | Author | Status |
|---|---------|--------|--------|
| 01 | [Motor start/stop with overload, E-stop and stuck-start protection](01-motor-starter-my-version) | Me | Logic complete. Tests complete. |
| 02 | [Same problem, expert-style reference design](02-motor-starter-expert-reference) | Claude (AI), reviewed by me | Tests complete. |

Both projects solve the same problem so I can compare my approach with a more experienced engineer's.

## Comparison of the two designs

| Topic | 01 (mine) | 02 (reference) |
|-------|-----------|----------------|
| Start held at power-up | First-scan flag + latched `Stuck_MEM` fault, needs Reset | `Start_Armed` bit: Start must be seen released once, no fault state |
| Stop / E-stop / overload inputs | TRUE = pressed or tripped (simplified) | Wired normally closed, TRUE = healthy (fail-safe) |
| Overload latch | Two rungs (latch + reset) | One `SR` block, set-dominant |
| Rungs | 7 | 4 |
| Visible stuck-button fault | Yes | No (could be added as an indication) |

## How I use AI

I use Claude (Anthropic's AI assistant) as a study coach and reviewer. Where a design or text comes from Claude, it is labelled. Project 02's design is Claude's answer to "how would an experienced engineer solve this?". The documentation in this repository was drafted with Claude's help and edited by me. I run and test everything myself, and I record actual test results, not expected ones.

## What I've learned so far

- PLCs solve rungs top to bottom every scan, so the order of rungs changes behaviour.
- A held button and a button press are different things: edge detection (`R_TRIG`) gives a one-scan pulse.
- Latched faults must not be clearable while their cause is still present.
- A program should never rely on writing to a physical input.
- Real stop and overload devices are wired normally closed, so a broken wire looks like a stop.
- Document assumptions and limits as carefully as the logic.

## Roadmap

- Add a simple visualization (Start, Stop, Reset, lamps) as v2 of project 01
- Timers: traffic light and delayed motor start
- Counters: parts counter with batch alarm
- Analog scaling: tank level with alarms
- Rebuild my best projects in Siemens TIA Portal (trial) with WinCC

## Disclaimer

These are learning projects in simulation. They are not certified safety functions and must not be used to control real machinery.
