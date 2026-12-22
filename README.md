# TRHC · A personal quantum computer

**Pablo Sousa** · Board design A2.1 · Simulation notes

I’m working on a board that combines analog electronics with an optical readout for spins in diamond. One question keeps coming up. When the detector sees less light, did the spin change, or did I just lose some light along the way?

![Simplified overview of the TRHC board](images/trhc.jpg)

*I’ve kept the proportions of the board. The parts are illustrative and the connections are omitted.*

## How I test a reading

For a science fair demonstration, I put a bridge in the simulation. The board has to decide whether to send a visitor across or take the long way around. A bad reading can waste a trip. It can also send someone across a closed bridge. I count those mistakes separately.

## Same cases, different revisions

I replayed the same 47,040 cases. The two columns have different denominators because the bridge can only be open or closed on a given trial.

| Readout | Detours when open | Crossings when closed |
|:--|--:|--:|
| [R160.18c](https://github.com/pablosousa7/TRHC/releases/tag/R160.18c) | 475 / 6,720 | 0 / 40,320 |
| [R160.18d](https://github.com/pablosousa7/TRHC/releases/tag/R160.18d) | 435 / 6,720 | 0 / 40,320 |

[Read the revision notes](CHANGELOG.md) · [Aggregate counts](results.csv)

These are simulated readout decisions. I have not fabricated the board.
