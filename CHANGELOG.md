# TRHC A2.1 · Readout history

Pablo Sousa · Retrospective simulation notes. Each tag marks a revision of the readout study.

## R160.18c · When a dim signal sends you the long way around

I wanted to show someone at a science fair what a bad optical reading would actually do. So I put a bridge in the simulation. If the bridge is open, you can cross. Otherwise you have to take a detour.

I started with a cautious rule. On a later replay of this revision, it suggested **475 unnecessary detours in 6,720 open cases**. It never suggested crossing in the 40,320 closed cases in that replay.

I had a good reason to keep the two counts separate. In a different diagnostic run the same rule sent someone across a closed bridge twice. An overall accuracy score made both mistakes easy to miss.

This is the baseline I used for the next revision. All the numbers here are simulated.
