# TRHC A2.1 · Readout history

Pablo Sousa · Retrospective simulation notes. Each tag marks a revision of the readout study.

## R160.18d · Why I passed on a version with fewer detours

I tried a change that brought unnecessary detours down from 475 to 378. Looking at that number alone, I would have kept it. But it also gave the go-ahead three times when the bridge was closed.

I kept a different revision. On the same 6,720 open cases, **18d brought detours down to 435**. Across the 40,320 closed cases I saw no incorrect crossings in this replay.

I matched the decisions one by one. The change fixed 44 detours and introduced four. Of the 435 that remained, 423 came from one group of tests where the main signal lost light. That gave me a much narrower question for the next round. Could I tell that the light had dropped before I trusted the reading?

These results come from the simulation.

## R160.18c · When a dim signal sends you the long way around

I wanted to show someone at a science fair what a bad optical reading would actually do. So I put a bridge in the simulation. If the bridge is open, you can cross. Otherwise you have to take a detour.

I started with a cautious rule. On a later replay of this revision, it suggested **475 unnecessary detours in 6,720 open cases**. It never suggested crossing in the 40,320 closed cases in that replay.

I had a good reason to keep the two counts separate. In a different diagnostic run the same rule sent someone across a closed bridge twice. An overall accuracy score made both mistakes easy to miss.

This is the baseline I used for the next revision. All the numbers here are simulated.
