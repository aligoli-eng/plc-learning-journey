# 02 - Motor Start/Stop (expert-style reference design)

The same problem as [project 01](../01-motor-starter-my-version/), solved the way an experienced controls engineer might structure it.

> **Attribution:** this design was produced by Claude (Anthropic's AI assistant) when I asked how an experienced engineer would approach the problem. I use it as a reference to compare with my own solution. It is not my own design. Documentation drafted with Claude's help and edited by me.
>
> **Status:** Built and tested by me in CODESYS.

- **Platform:** CODESYS V3.5.22.60 , Simulation Mode
- **Language:** Ladder Diagram (LD)

## Documents

- [I/O and variable list](io-list.md)
- [Functional description](functional-description.md)
- [Assumptions and limitations](assumptions-and-limitations.md)
- [Test table](test-table.md)

## What differs from project 01

| Topic | 01 (mine) | 02 (reference) |
|-------|-----------|----------------|
| Start held at power-up | `FirstStart` flag + `Stuck_MEM` fault + reset | `Start_Armed`: Start must be seen released once |
| Stop / E-stop / overload inputs | TRUE = pressed or tripped | Normally closed wiring, TRUE = healthy |
| Overload latch | Latch rung + reset rung | One set-dominant `SR` block |
| Rungs | 7 | 4 |
| Known gap | Stuck start needs a Reset | Reset and a fresh Start in the same scan can start the motor |

## Screenshots

- `images/ladder.png` - full ladder
