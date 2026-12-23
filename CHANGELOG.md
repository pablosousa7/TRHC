# TRHC A2.1 · Readout history

Pablo Sousa · Simulation notes. Each tag marks a revision of the readout study.

## R160.19c · Repeated readings

I replayed the failure from R160.19b and tested 32 more simulated profiles. With changing light between checks I counted 131,035 correct readings out of 131,072 on the new profiles. In dim light the count dropped from 116,238 to 80,552. The result also depends on which pattern repeats.

[All 33 comparisons](contrast.csv) use the same simulated signal observations for both readers. A reading counts only when both reported values match. Missing answers count as misses.

## R160.19b · A change I missed between checks

The hardest case I found this time was a loss of light that went away just before I checked again.

In one simulation the reader got 32,959 out of 131,072 readings right when I checked at the beginning and end of a batch. I moved those checks into the batch and got 130,977 right. I used the same number of checks in both runs.

I also tried changing the light only between checks. That fooled both approaches. In that case I was better off leaving the correction off.

The earlier test with a 20% loss tied to one setting is in the [comparison table](https://github.com/pablosousa7/TRHC/blob/R160.19b/phase-balance.csv) as well. All results are from a simulation with four repeatable patterns. The hardware still needs a physical test.

Pablo Sousa

## R160.19a · Four spins and a light loss I nearly missed

I tried two layouts for four electron spins in the TRHC simulation. In one, I wanted all four to interact as a chain. In the other, I wanted two pairs to work side by side. Spacing that helped the chain made it harder to tell the pairs apart.

I had to separate two questions. Could I prepare the state I wanted? Could I tell what had happened by looking at the light?

For the second question I put four different phase patterns into the simulation. The direct reading looked the same for all four. I added a step to make those differences show up in the light.

I then compared a long measurement with one that stops once both readings look clear enough. They made the same 18 mistakes in 131,072 simulated decisions. The second method used about 39% fewer measurement windows on average.

The part I found most useful was a failure. I took away 20% of the detected events early in each measurement. Changing the order of the exposures brought the number of correct decisions from 89,445 up to 131,038. But when I tied the loss to one setting instead of the time, both orders got exactly 89,229 right. I still need a way to spot that bias.

These are repeat runs under 16 simulated conditions. I supplied the patterns in software. The two pairs still share a sequential readout in this study. I haven’t built the board or measured physical qubits. The test says how well the reader recovered those patterns. It doesn’t establish a quantum speedup.

## R160.18e · What I learned by checking the light twice

I added a second check on the light in the simulation and went back to the same cases. Of the 435 unnecessary detours in 18d, the change fixed 411. It introduced one more. That left **25 detours in 6,720 open cases**.

Then I tried a harder test. In two runs with overlapping faults, 18e took **294 unnecessary detours in 4,608 open cases**. The previous revision took 1,153. Matching decisions one by one showed that 902 got better and 43 got worse.

In the 27,648 closed cases, the count of incorrect crossings went from 19 to zero. I’d be careful with that zero. Both runs used the same model and the same eight test positions.

What I still need to find out is how much light I can use for that second check before it starts making the first reading worse. I haven’t built the board yet.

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
