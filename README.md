# PLC Learning Journey

I'm an electrical engineering graduate in Konya, Türkiye, teaching myself PLC programming with free tools so I can work in industrial automation. This repository documents what I build, what I get wrong, and what I learn.

**Tools:** CODESYS (free IDE, soft PLC in simulation mode), Ladder Diagram (IEC 61131-3). No physical hardware yet.

## Projects

| # | Project | Status |
|---|---------|--------|
| 01 | [Motor start/stop with overload, E-stop and stuck-start protection](01-motor-starter-my-version/) | Logic complete, tested in simulation. |
| 02 | [Traffic light with flashing-yellow out-of-service state](02-traffic-light/) | Logic complete, tested in simulation. |

Each project folder has an I/O list, a functional description, an assumptions and limitations note, and a test table.

## How I use AI

I use Claude (Anthropic's AI assistant) as a study coach and reviewer. I design and build the programs myself, and Claude reviews them and points out problems. Where a review changed my design, I say so in the project's README. The documentation was drafted with Claude's help and edited by me. I run and test everything myself, and I record actual test results, not expected ones.

## What I've learned so far

- PLCs solve rungs top to bottom every scan, so the order of rungs changes behaviour.
- A held button and a button press are different things: edge detection (`R_TRIG`) gives a one-scan pulse.
- Latched faults must not be clearable while their cause is still present.
- A program should never rely on writing to a physical input.
- Real stop and overload devices are wired normally closed, so a broken wire looks like a stop.
- Self-resetting timers make simple pulse and cycle generators.
- Each output should have one writer: combine conditions in one rung.
- Document assumptions and limits as carefully as the logic.

## Roadmap

- Add a simple visualization (Start, Stop, Reset, lamps) as v2 of project 01
- Counters: parts counter with batch alarm
- Analog scaling: tank level with alarms
- State machines and function blocks
- Rebuild my best projects in Siemens TIA Portal (trial) with WinCC

## Disclaimer

These are learning projects in simulation. They are not certified safety functions and must not be used to control real machinery.
