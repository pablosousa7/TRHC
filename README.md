# TRHC · A personal quantum computer

**Pablo Sousa** · Board design A2.1 · Simulation notes

I’m working on a board that combines analog electronics with an optical readout for spins in diamond. One question keeps coming up. When the detector sees less light, did the spin change, or did I just lose some light along the way?

![Simplified overview of the TRHC board](images/trhc.jpg)

*I’ve kept the proportions of the board. The parts are illustrative and the connections are omitted.*

## Bench note · What changes when the probe draws current?

I added the input stages to the board layout and ran the same disturbances again. The earlier probe had read the signal without drawing any current. That made it a useful reference.

| On the same 3,981,312 simulated readings | Errors | Reversed signs |
| --- | ---: | ---: |
| Previous circuit | 77,233 | 527 |
| Unloaded probe | 23,582 | 59 |
| New input layout with estimated loading | 23,664 | 59 |

I expected the extra load to hurt more. Component variation turned out to matter more in this model. When I allowed the resistors to vary by up to 1%, I counted 33,415 errors. With a simulated calibration on the same set of parts I counted 23,641.

The timing check caught another problem. Some versions took too long to recover from overload. A faster second stage met the deadline across the range I tested. When I gave it the slower recovery time, it missed the deadline again in some cases.

The board layout now includes the input stages. I’m still modelling the final decision and calibration. I haven’t measured these results on a fabricated board.

## Bench note · A wrong sign costs more than a missed reading

I went back to the signal before the board makes its decision. Could I tell a brief disturbance from a real change using the readings I already had?

The first result looked good until I counted how often I got the sign backwards. In one noisy simulation the error count fell from 67,935 to 16,061, but the number of reversed signs rose from 435 to 1,383. I changed how I handle close calls and set aside a fresh set of inputs for the comparison.

On those 3,888 new simulated readings, the circuit in my layout got 64 wrong. The revised probe got 9 wrong. It fixed 59 readings and broke 4 that the circuit had right. I counted every missed signal as an error.

I then ran the same inputs through 1,024 noise draws each. Here’s the trade I’m making.

| Readout in simulation | All errors | Reversed signs within those errors |
| --- | ---: | ---: |
| Circuit in the layout | 77,233 | 527 |
| Probe, without the safeguard | 17,732 | 955 |
| Probe, with the safeguard | 23,582 | 59 |

I’d keep the safeguard for the next circuit test. One family of disturbances still gave me 16 reversed signs against 8 on the existing path. And the probe draws no current from the circuit in this simulation. I need to find out how much of the improvement survives when I connect a real load to those nodes.

## Bench note · Why the same 49 errors kept coming back

I changed the light monitor and ran the same 3,888 simulated readings again. I got the same 49 wrong. In 30 cases I saw a signal where there was none. In the other 19 I missed a signal. I never confused the two polarities.

I went back one step and compared what the circuit saw with what it kept. I found eight output codes that each stood for more than one answer. Even if I could pick the best answer for every code after seeing all the labels, I’d still get at least 26 readings wrong on this set.

In the simulation I could still see differences in the voltages before the final decision. A finer virtual probe kept those differences in the quiet test. Then I constructed a disturbance in the noise model that made a blank look just like a signal at all the inputs to that decision. I can reproduce that example at three time resolutions. I don’t know how often it would happen on a physical board.

The light monitor did pick up a few more short interruptions. With a response time of 55 nanoseconds assumed for both setups, it caught 6,721 of 9,000 before the light came back, up from 6,655. At the much slower setting of one microsecond it caught four, up from two. I’ve kept the previous setup available while I investigate the sensitivity to noise.

## Bench note · What I missed between two interruptions

I wanted to know why some receivers were still recovering when the light went out a second time. I tried setting up each simulated receiver before the test. Once I made that adjustment, I left it alone for both interruptions.

I cut the light for 1.5 microseconds, let it return for 1.5, then cut it again for 1.5. I counted a pair only when the monitor caught each loss before it ended and was ready again before the second one started.

| Simulated test | Previous setup | Adjusted setup |
| --- | ---: | ---: |
| Same 9,000 pairs as my last test | 6,516 | 9,000 |
| Separate sweep of 13,824 limiting cases | 9,934 | 13,824 |

The random trials missed a problem. When I tested close to the points where I change the adjustment, six of 4,096 cases failed. I moved two of those points and ran the same cases again at three time resolutions. All 4,096 passed each time. I used those cases to make the change, so they count as a regression check.

I also lost sensitivity to brief interruptions. For single losses lasting 0.1 to 1.25 microseconds, the monitor asked to block the reading before the light returned in just 2 of 9,000 trials, down from 67. I’m keeping both setups available.

The full readout still made 49 errors in the same 3,888 simulated readings. Catching two interruptions tells me something about the light monitor. I still have to establish how accurately it reads a spin on a physical board.

## Bench note · Two interruptions in the same reading

I went back to the 41 nanoseconds I reported below. I had let the detector current fall in a single step. When I stretched that transition to 160 nanoseconds in the simulation, 74 of the 512 cases missed the original deadline.

I changed three component values and kept the board layout. This time I interrupted the light twice, for 1.5 microseconds each time. I let the charge left by the first interruption carry over into the second. I counted a pair only if the monitor registered the first loss on time, recovered before the next one and registered that loss on time too.

| Time with the light back on | Previous circuit | Revised circuit |
| --- | ---: | ---: |
| 1.5 microseconds | 5,850 of 9,000 | 6,516 of 9,000 |
| 2 to 3 microseconds | 8,777 of 9,000 | 9,000 of 9,000 |

I used the same simulated conditions for both circuits in each row. With the shorter gap, the revised monitor still missed the separation in 2,484 cases. The first interruption had already triggered the block request in all of them. That distinction matters if I want to use the monitor to count events.

In a second sweep, the slowest recovery I found was about 1.79 microseconds. The 49 errors in the original 3,888 readings remain. I’m using two microseconds as a working interval for the next bench checks. These timings come from the circuit model. I haven’t measured a physical board yet.

## Bench note · The blank reading that changed my mind

My first change caught a short interruption in the light. Then a blank sample turned positive. I’d changed the electrical load on the detector. I corrected that and ran the old samples again.

For the comparison I used the same 1.5 microsecond interruption on both versions, with extra voltage margin and a range of response delays. I also gave the older circuit credit for the time it could still register the interruption as the light came back.

| Simulation | Interruptions detected |
| --- | ---: |
| Previous circuit, including recovery time | 7,803 of 6,000,000 |
| Revised circuit, before the light returned | 6,000,000 of 6,000,000 |

That second number looked a little too clean. I ran a separate circuit calculation that tracks charge at both inputs and limits how far the amplifier can swing. All 512 conditions passed at three integration steps. The slowest needed about 1.459 microseconds. That leaves roughly 41 nanoseconds.

At one microsecond the revised circuit still missed nearly a quarter of the cases in the larger simulation. The quick calculation reached the amplifier’s lower voltage limit in roughly three quarters of the 1.5 microsecond cases. I’m particularly interested in what happens when a second interruption follows the first. And when I replayed the original 3,888 readings, the same 49 errors were still there. I haven't measured these timings on a manufactured board.

## Bench note · What if the light comes back?

I cut the light for 1.5 microseconds and brought it back. In the nominal simulation the old circuit missed the interruption. The new one caught it on both outputs. Then I changed how long I let the detector take to respond.

| Simulated interruption | Previous board | Revised board |
| --- | ---: | ---: |
| 1.5 µs, fast response | 1,034,963 | 4,911,635 |
| 1.5 µs, extra voltage margin and variable delay | 0 | 2,782 |
| 3 µs, same extra margin and delay range | 2,275,667 | 5,294,131 |
| 4.4 µs, same extra margin and delay range | 5,993,943 | 6,000,000 |

Each entry counts how often the monitor had enough time to register a loss in the same six million simulated cases. I gave it no credit for time during recovery. The short gap is the one I still want to understand. The answer depends heavily on how the detector responds to a slowly falling voltage.

I also replayed the same 3,888 readings at three time steps. Both versions made the same 49 classification errors. These tests tell me about the interruption detector. Spin readout accuracy remains an open question.

## Bench note · I put a probe ahead of the display

I could turn the light off just before a reading and see a blank display, which is what I wanted. I’d missed something. Inside the circuit, a signal could still reach another input before it cleared.

I changed both outputs on a test version of the board. With the same interruption, I can now see the sign in memory while the output stays quiet. A steady signal takes about 15 microseconds longer to get through in the nominal simulation. It still arrives before the display needs it.

I ran six million paired timing checks in the simulator. The direct connection left a window for a pulse in 3,892,179 of them. The revised circuit let none of those pulses through. I also tried a sustained signal under each of the same conditions. All arrived on time. Those counts describe the cases I chose to stress. I can’t infer a field failure rate from them.

There’s a catch. When I switched the light back on after 1.5 microseconds, the detector missed the interruption. At 2 microseconds it caught it. That was one simulated setting. The output circuit can only act on a loss the detector registers.

I still counted 49 wrong decisions in the same set of 3,888 readings. The change helps with a brief pulse after a loss of light. It doesn’t help the receiver identify the state.

## Bench note · When the light cuts out just before a reading

I let the second detector veto a reading on a test version of the board. In one dark test, the old circuit accepted a reading in 1,600 of 4,096 combinations of component and supply limits. With the veto connected, that count fell to zero. These are deliberately chosen extremes. They tell me very little about how often this might happen in use.

Then I cut the light just before the circuit sampled the signal. At 1.5 microseconds it still let the signal through. At 2 microseconds it blocked it. The stored result cleared before the display came on in the sustained outages I tested, but another part of the circuit could see a brief pulse in between.

I also checked whether this change made the receiver any better at telling two states apart. In almost twelve million simulated readings, one adjustment saved two errors overall and gave me 24 more readings with the sign reversed. I’m keeping the old receiver as the reference. I want to catch that brief pulse before it can trigger anything downstream.

All of these checks ran in the board simulator. I haven’t measured a physical board yet.

## Bench note · What happens if the light goes out?

I had a receiver setting that got every one of 3,888 simulated readings right when the two channels saw the same disturbance. Then I turned off the light. The receiver still accepted a reading in 108 of 324 fault checks. I dropped that setting.

I also gave the original circuit the same lighting conditions as a new optical design. The original missed two readings. The new design missed thirty. I would have drawn the wrong conclusion if I had changed the lighting along with the hardware.

I can now watch a second electrical signal in the board simulator. It caught every complete blackout I checked. It can still look healthy when only the main path is blocked. I’ve kept it as a diagnostic while I work out how to use both signals together.

I checked the decisions at three time resolutions. In a separate noise simulation with nearly twelve million readings per setting, adding the load of that probe cost 288 extra errors. I’m keeping the previous circuit as my reference. Physical measurements are still pending.

## Bench note · I stopped assuming every reading started from zero

I went back to the two light pulses that gave me the same reading. I found an assumption in my simulation that I should have questioned sooner. I was starting each measurement with the sampling capacitors discharged. On the next reading, some of the previous charge can still be there.

I added a control for that starting voltage and changed how the receiver samples the pulse. At the nominal settings I could finally tell the blank from the negative input at each of the twelve combinations of drive and initial charge I tried.

Then I added noise. On the two troublesome pulses, tested with all three possible inputs, the error rate dropped from 32.86% to 14.06%. These are the very cases I used to work on the design. I wanted to know what would happen on other pulses.

| Receiver change | Reference error rate | Trial error rate |
| --- | ---: | ---: |
| First adjustment | 2.76% | 3.06% |
| Including noise while choosing the parts | 2.99% | 2.86% |

I used a different set of 1,296 fresh light patterns for each row. Within a row, both circuits saw the same patterns and noise seeds, giving 11,943,936 simulated readings per circuit. The second design cut sign reversals from 2,793 to 1,239 overall. In one group they rose from 555 to 872.

I also looked at the 94 mistakes the second design made in 3,888 readings before I added noise. In six cases a blank produced exactly the same receiver output as 71 negative inputs. I counted eight ambiguous outputs altogether. Even if I picked the most common answer for each output using the whole test set, I’d still get 44 readings wrong. That tells me where to look next. By the time the circuit makes a decision, some of the information is already gone.

I could get the error on the two difficult pulses down to 4.89% by changing one more component. Ten checks that had passed then failed. I kept that change out of the board design. I still need to establish how much variation the receiver can tolerate. All these figures come from simulation.

## Bench note · What happened when I tried the same pulse with a blank input

I had a positive signal that came back negative. After a change to the receiver, I got the right sign at all three drive settings. Then I tried the same pulse with the input blank. The board reported a negative signal every time.

I added a way to put two readings side by side on the virtual bench. I could see a difference in the voltages. By the time the circuit made its decision, the blank looked exactly like 22 negative readings in my test set.

I kept the settings fixed and tried 1,296 new light patterns with three inputs each. The change corrected 65 readings and spoiled 45. The error count fell from 113 to 93 out of 3,888. All three sign reversals disappeared in that run.

With noise added, I still saw 3,010 reversals, down from 7,968 in 11,943,936 simulated readings per version. The overall error rate fell from 3.37% to 2.93%. Two of the four groups got worse. These are different patterns from my previous note, so each comparison here uses its own baseline.

I also tried using the voltage difference to catch false alarms. That would have silenced about eleven good signals for every false alarm it caught. I left it out. Both versions are still on the virtual bench. I haven’t measured a physical board.

## Bench note · When two different inputs look the same

I went back to a light pulse that had fooled the receiver. The input was blank, but the board reported a signal. With the new settings the reading stayed at zero. Then I turned up the drive in a separate test and saw a mistake I care about more. A positive input came back negative.

I set the adjustments aside and tried 1,296 other light patterns, each with a blank, a positive and a negative input. The change fixed 59 readings and broke 20. That took the error count from 148 to 109 out of 3,888 in the simulation.

I also replayed those patterns with noise. The overall error rate fell from 4.09% to 3.10%, mostly because there were fewer false alarms. Two of the four groups got worse. Across 11,943,936 simulated readings per version, the number of sign reversals rose from 2,024 to 2,337.

I’m keeping both versions on the virtual bench. I want to know when the receiver loses the distinction between two inputs and when it still has enough information to make a better decision. I haven’t measured this on a physical board.

## Bench note · What does the board see when nothing is there?

I started with an empty input. A brief change in the light made the circuit report a positive signal. I could get rid of that error by changing the drive and the gain together. Then I moved the same disturbance a little and got another false signal.

I kept nine groups of light patterns out of the adjustment. They gave me 972 disturbances to try with three inputs each. In simulation, the revised circuit corrected 162 readings and got 86 previously correct ones wrong.

| Readout test | Previous | Revised |
| --- | ---: | ---: |
| Errors without added noise, out of 2,916 | 190 | 114 |
| Error rate with simulated noise | 9.32% | 4.15% |
| Error rate with noise and wider component variation | 10.50% | 6.23% |

The noise runs repeat the same inputs. They tell me how sensitive the result is to the assumptions in the simulation. I also went back to an older set of 324 readings. Errors there went up from 23 to 26 without added noise.

One detail matters more to me than the average. In 34 readings the last stage saw exactly the same pattern. Half came from an empty input and half from a positive signal. Whatever answer I assign to that pattern, I’ll get at least half of those readings wrong. I need to keep more of the information that reaches the receiver.

## Bench note · Did I fix the fault or just move it?

I thought I’d fixed a missed signal. Then I moved the disturbance along with the point where the board took its reading. The fault came right back. I could still tell the two directions apart at the inputs, but both came out as zero.

I changed how the circuit combines the readings. I used one set of 108 light patterns to work on that fault, then tried another 108 around the same part of the cycle. Each pattern got three runs, one with no signal and one in each direction. On that second set the number of errors went from 43 to zero without added noise. With simulated noise, the error rate fell from 16.01% to 4.13%.

I also tried 108 patterns spread across a wider interval. That test told a different story. Errors went from 26 to 23 without added noise, but the noisy result got a little worse, from 10.66% to 10.80%. I’m keeping both versions on the bench.

Those comparisons use the same capture timing. Each noisy row below compares the same set of inputs over 1,990,656 simulated readings per version. Repeating the noise doesn’t give me more distinct light patterns.

| Test | Earlier circuit | Revised circuit |
| --- | ---: | ---: |
| New patterns near the fault, errors with noise | 318,720 | 82,299 |
| Wider interval, errors with noise | 212,190 | 214,945 |

I ran these tests on the virtual board. I haven’t measured the error of a built device against the simulation.

## Bench note · What did I lose by cutting false alarms?

I’d been treating every drop in the signal the same way. This time I let the circuit keep track of when part of the readout went out of range. I kept the old version on the bench so I could feed both versions the same disturbances.

I tried 432 new light patterns. For each one I ran a blank and a signal in each direction. The number of wrong readings went from 107 to 86 out of 1,296. When I repeated the test with noise, the error rate went from 11.80% to 10.68%.

The short pulses gave me a reason to slow down. In that part of the noise test, the revised circuit made 70,580 fewer false alarms and missed 34,568 more of the signals I inserted. That’s about one extra miss for every two false alarms I got rid of.

I’ve kept both versions. I want to know what happens during that pulse before I decide which one belongs on the board. These results come from a circuit simulation. The noise runs reuse the same 432 patterns.

## Bench note · When a stronger signal looks like zero

I found a problem in the way I was reading the board. A strong disturbance could push the signal so far out of range that it counted the same as silence. My first change caught more signals. It also got the direction wrong more often once I added noise. That’s a bad trade for this readout.

I tried a second adjustment on the same layout. I put more distance between the decision thresholds and checked it against the original circuit on three fresh sets of disturbances.

| Simulation | Previous circuit | Second adjustment |
| --- | ---: | ---: |
| Wrong readings without added noise | 123 / 972 | 92 / 972 |
| False alarms in that run | 22 | 23 |
| Wrong readings with noise | 16.19% | 12.66% |

I used 324 disturbance profiles, each with a blank and two signal directions. I replayed them with the same noise on both circuits. Those repeats tell me how the circuit behaves under the noise I modeled. They don’t give me millions of different environments.

What I’m looking at next is the extra false alarm. A short change in the light can still look like a real signal. These are board simulations. I haven’t measured the error on a built board.

## Bench note · Where did the signal go?

I connected a new readout to both decision lines in the board simulator. I wanted to see if the information I could see with the probe would survive the trip to the output.

I kept one set of disturbances out of the design search. The old circuit missed 73 of 324 decisions there. The new one missed 56. The separate probe still did better, with 11 misses.

Then I replayed the same set with noise. I gave all three readers the same noisy samples each time.

| Reader | Error rate in the simulation |
| --- | ---: |
| Previous circuit | 26.91% |
| Revised circuit | 20.04% |
| Separate probe | 8.14% |

I had been watching for a positive signal coming out negative, or the other way around. That happened much less often. Now most of the errors look like silence. The signal is there and the circuit reports zero. That’s what I’m looking into next.

I ran this with three noise seeds. The number of distinct disturbances is still 108. I haven’t built the board yet, and the model doesn’t capture all the effects of connecting the extra electronics.

## Bench note · A pulse came back

I tried changing the light while the board was reading a signal. At first I left the light at its new level. Then I let it come back before the readout finished. That second test caught something I would have missed.

In the first simulation the previous circuit missed 192 of 324 decisions, including 99 it held back. Changing what I could on the existing board brought that down to 24. Then I moved the disturbance into a part of the readout that mattered more to the new circuit. It missed 93 cases there. The intermediate version had missed 67.

I also tried reading the same signals with a separate probe in the simulator. On a fresh set of 108 disturbances, each tried with three inputs, the circuit missed 88 of 324 decisions and the probe missed 11. Those counts are for the nominal run. With simulated noise the probe missed 7.10% of the trials on that set.

The probe can see information that gets lost before the board makes its decision. I still have to find a way to keep that information in the circuit. These are results from the virtual bench. I haven’t measured the error on a manufactured board.

## Bench note · I moved the fibre

I’d been changing the brightness by a few percent in the simulation. This time I moved the end of the fibre and let the optics determine how much light reached each detector.

A shift of five micrometres was enough to show me what I’d missed. In one direction, one channel lost about 0.8% of its light and the other lost about 1.9%. Subtracting the second reading could actually make things worse.

I changed which angles the reference detector could see. Then I set aside a separate set of movements and times to check the idea. I used the same three inputs as before and counted every rejected reading as a failure.

| Simulated receiver | Failures before adding noise | Estimated failure rate with noise |
|---|---:|---:|
| Simple opening | 13 of 324 | 6.83% |
| Shaped opening | 0 of 324 | 1.98% |

That comparison assumes the fibre preserves the angles of the returning light. I also tried the opposite extreme. When I scrambled all the angles, the benefit disappeared in the wider movement test. I still need to find out where an actual assembly sits between those extremes.

There’s a more basic problem too. If I change just the signal channel after the paths separate, the reference misses it. In that test the estimated failure rate was still about 59%. I’m keeping both results here because they tell me which part of the optical path to work on next.

## Bench note · I moved the same disturbance to the other side of the sample

In the last test, a blank gave me a negative reading. I wanted to know whether I could catch that by watching the light going in.

I tried the same 324 cases twice in the board simulator. Each run included blanks and pulses of both signs. First I changed the light at the source. Then I kept the source steady and changed how much light reached the receiver on the way back. I counted a rejected signal as a failure.

| Where I changed the light | Previous setting | With a reference |
|---|---:|---:|
| At the source | 60.81% | 2.29% |
| On the return path | 60.81% | 61.01% |
| Steady light, for comparison | 0.68% | 1.58% |

These are estimated failure rates for one simulated setup with noise. I chose fairly abrupt changes for the first two rows. I don’t know how often they’ll happen in use.

There was another surprise. I switched the light off entirely and the first version gave me a perfectly ordinary zero. The circuit was supplying enough of its own signal to hide the failure. I changed the limits and tried cutting the light in three places. The revised version flagged all three cuts at the nominal settings.

I’m keeping the reference as a test option. It helped when the source got brighter or dimmer. A change on the way back was invisible to it, and under steady light it made the reading worse.

## Bench note · What got through on a blank

One strong pulse kept getting rejected in the simulation. I moved the receiver’s operating point and kept the gain the same. The pulse came through on all three time steps I tried. The weak pulse from my last note still had about a 1.27% chance of being missed with 20% of the light gone.

Then I left the signal blank and changed the light partway through the reading. I tried six changes at 18 different times. Here’s what came back.

| Simulated receiver | Correct zeros | False signals | Blocked or out of range |
|---|---:|---:|---:|
| Previous setting | 41 | 43 | 24 |
| Shifted operating point | 41 | 47 | 20 |
| Extra protection on both outputs | 3 | 30 | 75 |

I checked the four readings that changed. In each one the light went up 5%. The earlier setting flagged the reading as invalid. The new one gave me a negative signal when there was nothing to detect.

I’m keeping the previous setting for now. The next thing I want to measure is how much the light itself changes while I’m reading the signal. I chose these 108 disturbances to look for failures. I still need measurements to find out how often those changes occur on a built board.

## Bench note · I took some light away after calibration

I wanted to see if the receiver could adjust to a change in the light during a reading. I set it up once, cut the light by 20% and ran the same pulses again. On the weak signal from my last note, the chance of missing it fell from 5.41% with a fixed threshold to 1.27% with the new circuit. Then I tried a blank. False alarms went up from 0.19% to 0.83%.

I ran two groups of simulated assemblies with that loss. Each group had 1,280 test conditions. I counted a blocked reading as a failure and repeated the noise test with three seeds. One in five inputs was blank.

| Simulated group | Fixed threshold | Revised receiver |
| --- | ---: | ---: |
| E, average failure rate | 0.0476% | 0.0306% |
| H, average failure rate | 0.0664% | 0.0353% |

That mix of inputs matters. In group E, if I give a false alarm and a missed signal the same cost and keep the mix within each class, the fixed threshold comes out ahead once about a third of the inputs are blank.

I also found a strong pulse that the revised receiver blocked in a third group. I changed the gain and got the reading back. When I tried that change on group E, the worst case went from 1.27% to 3.61%. I’ve kept both settings in the bench so I can replay that failure. I still need a way to choose the setting before I know what the board will see.

These are simulations of the optical receiver. I haven’t measured a physical board or the fidelity of a single spin.

## Bench note · What happens if the light changes after setup?

I kept the LED current the same and tried to collect more light. A wider acceptance angle looked promising until I checked the bends in the fibre bundle. All seven paths were too tight for the fibre I wanted to try. I changed the routing above the board and checked the optical coating over the wider range of angles. I also changed how I set the receiver gain.

I used the same four groups of simulated assemblies as in my previous note. With the tapered tip, the average failure rate fell from 0.188% to 0.0102%. Those groups already informed the design, so I tried a fifth group with extra losses at both ends. There the average went from 0.481% to 0.038%. One blank still had a 1.33% chance of triggering a false alarm in the model.

I tried taking 20% of the light away at two different points. The receiver saw the same dim signal in both tests. When I set it up first and then cut the light, the error on that signal went from 0.44% to 5.41%. When I set it up with the loss already present, it came down to 1.27%. There was a catch. On a blank input the false alarm rate rose from 0.19% to 1.06%. That tradeoff is what I’m working on now.

The straight tip still failed on that input with the settings for the tapered tip. I’m keeping it in the bench as a control. All of these figures come from the optical readout simulation. I haven’t measured a physical assembly.

## Bench note · When the detector sees too much light

I thought sending more light back through the sample would make the weak readings easier to pick up. It did. Then I tried the brightest assembly in the simulation. The receiver went out of range on every one of its 160 inputs.

I tried changing the receiver on its own and got a slightly higher error rate. What helped was setting it up once for the light each assembly actually collected in the model. I left that setting alone for all 160 inputs, including the ones where the receiver should have stayed quiet.

| Simulated conditions | Earlier design | Revised design |
|---|---:|---:|
| 42 °C | 0.758% | 0.191% |
| 45 °C | 1.194% | 0.213% |
| 49 °C | 0.550% | 0.106% |
| 44 °C, a separate check | 1.242% | 0.241% |

Each row covers eight simulated assemblies with the same tip geometry. I used the same noise draws on both sides and counted a blocked reading as a failure. I changed several conditions along with temperature, so the table can’t tell me what temperature alone did.

The average hides a case I care about. On the last check, one input with no signal still had a 6.28% chance of a false alarm in the model. I can move the threshold again, but that also makes it easier to miss a weak signal.

The choice of tip matters. With a straight tip and the same receiver setting, the model missed one weak input about 98% of the time. That geometry is outside the table.

These are simulations of the optical receiver for an ensemble of spins. I still need to establish how much stray light gets through the actual optical assembly.

## Bench note · The pulse I kept coming back to

I went back to the six simulated assemblies where I had been getting false alarms. Changing how I excited the sample helped when there was a signal. On the blanks I got exactly the same count of mistakes. I changed the receiver too, and the false alarm rate on those six fell from 3.11% to 0.35%.

I repeated the test with another set of simulated parts and found three cases where too much power came back toward the source. I kept that design in the comparison. It still had the lowest average error on one set of readings.

I revised the circuit and used data from the same family of capacitors to model both boards. I used the same temperature estimate and the same noise draws for each pair. Here’s how often the receiver made the wrong call.

| Simulated sample | Earlier circuit | Revised circuit |
|---|---:|---:|
| Eight assemblies at 45 °C | 3.80% | 1.20% |
| Eight further assemblies at 42 °C | 1.95% | 0.73% |

I used 160 inputs per assembly, including 32 blanks. I repeated the noise test three times. The revised circuit stayed within the reflected power limit I set across the cases I checked.

There’s one weak pulse at 45 °C that I can now replay on the board in my simulator. The estimated chance of misreading it fell from 46.10% to 20.94%. That’s still roughly one miss in five. If I look at the average alone I’d walk right past it.

These are circuit simulations. I haven’t measured the error on an assembled board.

## Bench note · I got the weak signal back. Then I checked the blanks.

I used to set the light level at the end of the fibre in the simulation. This time I started at the board’s power supply. Two assemblies with the same circuit could send very different amounts of light to the detector.

I tried turning up the gain. It brought the weakest signal back and pushed the brightest one out of range. So I tried taking a reference reading first and choosing a fixed receiver setting for each assembly. I kept that setting for every pulse, including the blanks.

I set aside eight more simulated assemblies for a final check. With noise off, the shared setting got 959 of 1,280 readings right. It blocked 320 and misread one. With the reference adjustment I got 1,280 right. With noise added, the failure rate fell from 26.60% to 1.72%. I counted every blocked reading as a failure. I ran three sets of noise draws over the same cases.

The part I’m looking at now is what happens when there’s no change to detect. On the six assemblies where both settings let the readings through, false alarms went up from 0.77% to 3.11%. One of those six assemblies actually did better overall with the old setting.

These are simulations of the readout. I still need to find out how much background light reaches the detector in an assembled unit.

## Bench note · When the old receiver worked better

I had been telling the simulation how much current reached the receiver. That skipped the part I was least sure about. How much light actually makes it back from the sample?

I changed the bench so I could start with light at the end of the fibre and follow it through the sample to the detector. I picked a low light level using the new receiver, then set aside the adjustment and tried both receivers on two other simulated assemblies.

With noise off, the old receiver got 228 of 640 cases right. It rejected 386 and gave the wrong answer on 26. The new one got all 640 right. I turned the light up and the old one got all 640 right too.

What changed my mind was the blank. With more light and the same random draws scaled to each receiver’s noise level, the old one gave 795 false alarms. The new one gave 1,649,741. Those counts are out of 125,829,120 simulated decisions per receiver, including the cases with a signal. They cover repeated noise draws across the same 640 cases.

I’m keeping both versions on the bench. The missing measurement is the light available at the fibre tip with the board driving the source. Until I have that, I can’t say which receiver I’d put on the board.

## Bench note · Where the light lands

I went back to the 29 cases that got worse in the last run. I’d been using one number for the field in the diamond. That left me with a question. Would I get the same answer if the detector collected light from the edges too?

I changed the board layout near the sample and ran the old and new layouts through the same simulation. I kept the available drive power fixed. With light collected from a small central region, the estimated error rate fell from 0.405% to 0.022%. I repeated the comparison over the full face of the crystal. The previous layout missed a weak signal that the new one picked up.

Then I tried a less forgiving assembly. I took the case with the weakest field at the centre from a separate set of 6,144 variations. With the full face in view, 15 of 160 conditions lost their electrical margin. A different threshold recovered all 15, but it also made the detector more likely to report a signal on a blank.

Each noise comparison used the same draws for both layouts, with three seeds and equal weight for all 160 conditions. The light profiles are assumptions. I still need to measure where the light actually comes from in the assembled head before I choose a threshold for it.

## Bench note · One more check on the blank

I kept the slow startup that fooled the last version. This time I varied how fast the light came on and how fast the detector responded to the field. I wanted to find out whether fixing the blank would also erase a weak signal.

In the circuit simulation, the blank now reads −0.053 mV, inside the neutral range. The two weak signals came through with opposite signs, as expected. The circuit takes about 96 µs longer to report a result under nominal conditions.

I then added an estimate of detector noise. Across 160 test conditions, the simulated error rate fell from 4.34% to 0.45%. I used the same noise draws for each revision and gave every test condition equal weight. The new version made fewer errors in 49 conditions, more in 29 and the same number in 82.

One of those 29 matters to me. It’s a blank that the previous version already handled well. The revised circuit also accepts a narrower range of light levels. I’ve kept both versions on the virtual bench while I work on that tradeoff.

The noise estimate covers three sources. I still need a measured noise spectrum for this assembly before I can say how often the physical board would get it wrong.

## Bench note · What I missed on the first pass

I went back to the blank from the last run. The light looked steady when the board made its decision. It was still changing when the board took the first reading.

I tried giving that early reading less influence. It worked until I let the light rise by half a percent and fall back again. That was enough to fool my first design. I kept this example and changed how the circuit combines the readings.

With the same slow startup, the simulated blank went from +0.469 mV to +0.002 mV. I also checked a weak signal that the earlier version missed. This time it came through with the correct sign. Both values are referred to the input. The gain changed, so I checked the result against the old threshold as well.

I set aside 288 more conditions to check the revised circuit. The earlier version ran out of electrical margin in four. The revision kept its margin in all 288. I can make it lose margin in three by adding another 30 µV of uncertainty to each reading.

These are circuit simulations. I still need to establish how much noise the detector actually contributes. I also have a slower startup that gives a false reading in the opposite direction.

## Bench note · When the detector saw something that wasn’t there

I started with a blank. I switched on the simulated light and removed the part of the signal that depends on the magnetic field. The board still gave me a positive reading.

The first sample was being taken while the light was coming up. By the time the next one came along, the light was brighter. I was comparing two different moments in the startup.

I changed when the circuit takes its samples and how it holds them. In one of the more difficult startup tests the reading went from 2.75 mV to 0.055 mV. I kept the decision threshold at 0.30 mV. The board stayed neutral on the blank and picked up the weak signal when I put it back.

I can still make it fail by slowing the startup further. I’ve kept that case on the bench. I want to find out how the circuit can tell when the light has settled on its own.

I ran these tests on the virtual board. The actual startup curve is still an open question.

## Bench note · I had to change where I measured the current

I went back to the test that gave me a zero. I had put a threshold in the simulation and the model ignored everything below it. When I followed the current in the coil from the start, I found it was already at 3.70 mA when I asked the circuit to stop.

That changed the experiment. This time I waited for each version to reach 1 mA, then interrupted it. The current kept climbing. In the previous version it peaked at 9.15 mA. With one component value changed, it peaked at 2.37 mA.

I tried the same thing much later in the pulse. At 70 mA the two peaks were only about 0.09 mA apart. The change also delayed the rise of the pulse I actually want by about 1.69 microseconds.

These are circuit simulations. I still need to check what that delay does to the optical measurement. I’ve left the earlier entry below so the change in method is visible.

## Earlier threshold model · The fault moved

When I changed the circuit and repeated the interruption at exactly the same time, the simulation showed no current.

I checked when the new circuit actually started to conduct. It was a little later. So I moved the interruption by the same amount and ran the test again. The pulse was still there.

At the nominal settings the simulated peak fell from about 3.05 mA to 0.34 mA. I also found conditions where a slow response made the change worse. I’ve kept both tests on the board view because I want to see when the improvement disappears.

Those numbers come from an electrical model. I’m still working out how much the remaining pulse could disturb the experiment.

## Bench note · I checked the coil with the indicator off

I had been watching the wrong signal. The indicator could stay dark while another part of the board was still responding to the request.

I followed the path to the coil in the board simulator. In a complete cycle I got the two pulses I expected. With one safeguard bypassed for comparison, I got four. The extra two appeared as the circuit discharged.

Then I moved the interruption close to the start of each pulse. In some cases the switch began conducting just after I had withdrawn the request. I tried an extra discharge path. It helped when it responded early. When I allowed more delay, I found cases where it made things worse.

I’m keeping the change in the simulator for now. I repeated the calculations and checked the current decay with a second method. I still need a measured waveform to check how close the model is to the board. This test covers electrical drive only. I haven’t measured a spin with it.

## Bench note · I started the next test with the indicator on

My last test ended just before the signal reached the indicator. This time I followed it further. Starting with the display off had hidden a problem. If I interrupted a request for a microsecond and brought it back, the voltage left over from the previous reading could still let the old result through.

I changed the circuit so a returning request has to get its own confirmation. I ran 1,088 request profiles in the simulator, each with 512 variations of the display circuit. In the model, 776 profiles were blocked pending confirmation and all 276 profiles with a confirmed new cycle could proceed.

That leaves 36 I can’t call either way. Most involved a 50 ns interruption. Four were close to the point where the circuit decides whether a new cycle has started. I also saw a higher peak current in the revised control path.

This checks the electrical signal that enables the indicator. The optical readout and the signal that arms the spin experiment need separate checks. I haven’t measured either one on a finished board.

## Bench note · A fault that ends too soon

I tested the contact again, this time while the board was still deciding whether to show a reading. I opened it and let it close before the decision. By the time the circuit checked, everything looked fine. I’d been checking too late.

I replayed the same simulated signals with two different rules for when to record permission. With the heavier sensor load and a 9 ns break halfway through the wait, the earlier check kept the old reading blocked in all 1,824 timing cases. Waiting until confirmation missed the break in all 1,824. For that comparison I held the assumed loss of pulse width constant.

Then I moved the break closer to the decision and varied the load. In the heavier of the two loads, one nanosecond changed the result. At 42 ns of warning I still had 456 cases out of 5,472 where I couldn’t count on the block arriving in time. At 43 ns that count dropped to zero for the same set of 9 ns interruptions. Shorter interruptions could still slip through even with more warning.

These are timing calculations on the board layout. The checks stop at the inputs of the gate I added. I still need to establish what reaches the display when the two signals arrive almost together.

## Bench note · What happens when the contact closes again?

I had been shortening the interruption to see how fast the reset could respond. I tried the other direction and left the contact open for 6 ms while holding the command steady.

In the earlier simulation, closing the contact produced the kind of transition the latch uses to accept a new request. I had never sent one. The reset also rose too slowly to predict the latch state reliably. I changed the routing so that reconnecting the contact can’t recharge the request filter through that path.

In 31,104 simulated sequences with the longer interruption, the revised circuit kept the earlier result blocked. I then released the command for 6 ms and applied it again. Every sequence produced a fresh edge. A shorter pause of 1 ms missed the new request in my nominal case.

I also repeated the short interruption test at 50 pF. With the same positive input bias, the earlier layout failed 1,887 of 124,416 cases at 8 ns. The new one passed that set. At 7.5 ns I still counted 29 failures.

This is a simulation of the control circuit with power and command initially stable. I still need to verify startup and the timing of the actual components. These tests say nothing about the speed of a quantum operation.

## Bench note · A reset I could miss

If I interrupt a command and then reconnect it, I want the old result to stay off the display until I ask for it again. I looked at the first part of that sequence. Can the board detect the interruption and deliver a reset?

I tried a shorter interruption and a heavier load on the sensor. Then I changed where the contact gets its drive. I kept the same voltage and pulse requirements for both layouts.

| Simulated interruption at 50 pF | Previous layout | Revised layout |
| --- | ---: | ---: |
| 10 ns | 390 failures | 0 failures |
| 9 ns | 44,498 failures | 0 failures |

Each entry covers 124,416 circuit conditions with the same input bias. The two drivers have different electrical ranges. I also ran a comparison with both set to the same output resistance. At 9 ns, I counted 13,601 missed or inadequate resets in 41,472 cases on the earlier layout and zero on the revision.

I can still make it fail. With an 8 ns interruption the revised layout missed the reset requirements in 1,887 cases. The local circuit also draws more current. One number I want to measure is how much of the pulse the receiver loses. My present assumption leaves less than a nanosecond of margin in the 9 ns test.

These results come from the virtual bench. They cover one control path after the command has settled. I haven’t measured a physical board or a spin with this test.

## Bench note · Where the pulse disappeared

I went back to the 5,063 cases that failed at 45 pF. In 1,512 of them the model delivered no pulse to the latch. In 3,546 the voltage stayed too high. The last five were easy to misread. They reached the right voltage, but the pulses were between 2.657 and 2.695 ns wide. The minimum was 2.7 ns.

I kept the board layout and changed five resistor values. I also added the electrical load of the comparator inputs to the bench. In one of the cases I traced, the original signal stayed past the sensing threshold for 3.545 ns. The revised circuit held it there for 6.713 ns. My model allows for a loss of 5 ns along that path. I still need to measure that assumption.

| Simulation at 45 pF | Cases | Failures |
| --- | ---: | ---: |
| Previous circuit, original test | 124,416 | 5,063 |
| Revised circuit, original test | 124,416 | 0 |
| Revised circuit, loaded inputs | 124,416 | 0 |

I tried to find out how far that result would hold. At 50 pF with the input load included, 390 cases failed. I also shortened the opening of the contact from 10 to 9.5 ns. At 45 pF, 61 cases failed in the group of 41,472 I checked. The revised circuit asks more current from the driver.

These are simulations of a control signal. I’m keeping the time and load limits with the results so I can check both when I have a board to measure.

## Bench note · One command, two crossings

I thought I could fix a current peak by changing one resistor. Then I disconnected the long trace in the simulation. The peak dropped, but it was still above my target. That sent me back to the short piece of copper right at the controller.

I tried a different way of sending the command. In one of the fastest cases I noticed something odd. The voltage reached the margin I had set, dipped back under it and crossed it again. I could still see both crossings when I cut the time step from 4 to 0.5 picoseconds. I wanted one clean crossing before I could trust the timing.

I kept the total resistance the same, changed where it sat along the trace and tried a small filter. After choosing the values I set aside the cases I had used to adjust them. I ran both versions on three fresh batches of simulated signals, with the same inputs in each pair.

| Batch | Cases | Control failures | Revised circuit failures |
| --- | ---: | ---: | ---: |
| A | 4,096 | 193 | 0 |
| B | 4,096 | 161 | 0 |
| C | 4,096 | 183 | 0 |

There was a tradeoff. The highest current at the controller pin across those batches went from 6.73 to 7.10 mA. In a separate test, the circuit further down the line still missed 5,063 of 124,416 cases at the heaviest load I tried.

All of this is from the virtual bench. The test tracks the voltage margin on a control line. I haven’t measured it on a fabricated board or established how accurately it predicts a spin measurement.

## Bench note · I was looking too early

My first pass rejected every one of the 30,720 combinations I tried. I went back to the waveforms. Some pulses lasted long enough, but they started later than the window I had picked for the test. I kept the required duration and let the window move. That left 2,954 combinations worth a closer look.

I then changed the input circuit and routed the new parts on a working copy of the board. With a 35 pF input load, the previous design had failed 6,208 of 41,472 cases. I ran those conditions again with the revised layout, this time at three different loads on the reference input. All three sets passed. At 45 pF the revised design failed 6,539 of 124,416 cases.

I also checked the pulse duration by solving the circuit a second way. The two calculations agreed closely. They can still be wrong together if the model leaves out something important. The switching response of the actual devices is one thing I still need to measure.

These are simulations of the control circuit. I haven’t measured the board’s quantum performance.

## Bench note · What was I measuring against?

I kept the switch opening at 10 ns and changed the load on the input. At 30 pF the circuit missed 13,598 of the 41,472 cases I tried. I had been letting the signal and the voltage I measured it against drift apart. Changing the source of that reference alone brought the misses down to 3,472. After I adjusted the input network, the simulation caught all 41,472 openings.

Then I tried 35 pF. The adjusted circuit missed 6,208. Moving the reference on its own actually made things worse at that load.

I used a 5 ns allowance for pulse shortening throughout this comparison. I picked the component values using the simulation. Three further batches of 4,096 cases passed with loads between 16 and 30 pF. They all use the same electrical model, so they share its blind spots. I still need to check the switching waveform and the startup current against measurements.

This test covers one control input on the board. It doesn’t measure qubit performance.

## Bench note · A different result at the receiving end

I moved the simulated probe from the sensor input to the device it drives. I had been timing the interval between two threshold crossings. What I needed to know was whether the next device actually received a usable signal. Two more cases failed when I included the load on that line.

I tried letting the line return to its resting voltage more slowly. In one simulation I shortened the drive pulse by 3.1 ns and all 5,184 cases still met the electrical checks. At 3.7 ns, 607 failed. In 559 of those, the voltage never got low enough. The other 48 reached the required low voltage but failed the pulse width check.

I chose the parts using these cases. The amount of shortening is an assumption I varied. I still need the actual pulse shape. I also saw a current spike at startup that would be easy to miss if I only looked at a circuit that was already running.

This is a simulation of the control input. It tells me nothing about how accurately the board can read a spin.

## Bench note · A pulse I kept missing

I shortened the interruption at one input until my simulated circuit missed it every time. Changing one part made the input more sensitive. It also brought the starting voltage so close to the switching point that sometimes the input wasn't ready for the next event.

I tried changing two parts together. On the same 1,728 combinations of electrical assumptions, the original input missed every event. One pair passed 1,726 checks. Another passed all 1,728. I used those cases to choose the parts. The count tells me how the design behaves on that grid.

Then I increased the load one step past the grid. Six of 288 simulated pulses came out too short. I left that test on screen. There’s another cost too. In the nominal simulation the revised input draws about 2.7 times as much steady current.

I'm keeping the change in the simulator for now. The calculation stops at the receiver input. I still need to check what reaches the latch and compare the timing with a measured waveform.

## Bench note · Why I stopped trusting one of my plots

I changed a resistor in the board drawing and got exactly the same curve. I went back to the input table and found the old value there.

I connected the input probe to the open drawing and ran the test again. This time I could see a difference. With the same brief interruption, one setting produced a pulse long enough to pass my timing check in all six conditions I tried. The other met the same criterion in three. Those are six choices of input and wiring assumptions, so I can't turn that count into a reliability figure.

I also checked the calculation on 393,216 synthetic circuits, in three groups. The local run and a separate run of the same code on Kaggle agreed. That checks repeatability. Both runs can share the same wrong assumption about the board.

The number I still want is the difference between the calculated crossing time and a measured one. I have no physical measurement for that yet.

## Readout study · What if the same reading keeps coming back?

I had a test where the light changed between checks. The last reader did badly on it. I kept the simulated detector counts and changed how I read them. I went from 33,169 correct readings to 131,055 out of 131,072. Four readings I used to get right went the other way.

Then I tried a fresh set of 32 simulated profiles. I also asked a question I'd missed the first time. What happens if the answer stays the same for the whole run?

| Correct readings out of 131,072 | R160.19b | R160.19c |
| --- | ---: | ---: |
| Steady light | 131,050 | 131,055 |
| Loss changes between checks | 33,473 | 131,035 |
| Loss alternates quickly | 105,158 | 130,826 |
| Dim light | 116,238 | 80,552 |
| Only pattern 00, changing loss | 131,072 | 131,048 |
| Only pattern 11, changing loss | 1 | 57,756 |

That last pair of rows is the one I'm watching. Under the same change in light I missed just 24 readings of one pattern and 73,316 of the other. A test that mixes all four patterns hides how much the reader depends on variety.

Across the [33 simulated conditions](contrast.csv), the new reader did better in 25, worse in seven and tied in one. It can use later readings in the same batch, so I still need to account for that wait. These are simulated readings. I haven't installed this version on a physical board.

## Earlier study · What happens when the light comes back?

One line in my last test bothered me. I changed the order of the readings and got exactly the same score twice. Both times the reader missed 41,843 patterns.

I ran that case again with a different way of preparing the measurement. This time I counted 31 misses. Eight of those were patterns the earlier reader got right.

On a separate set of 32 simulated conditions I kept the same cap on the number of measurement windows. With a 20% loss tied to one setting, the score went from 90,825 to 131,052 correct readings out of 131,072. The average number of measurement windows fell from 13,151 to 10,074.

Then I let the light change during a batch and come back before the last check. A check at each end missed the change. I tried spreading the same number of checks through the batch.

| Correct readings out of 131,072 | Checks at both ends | Checks throughout |
| --- | ---: | ---: |
| Steady light | 131,062 | 131,056 |
| Temporary change during the batch | 32,959 | 130,977 |
| Change only between checks | 32,979 | 33,169 |

That last row is why I’m keeping the correction optional. With the correction switched off, I got 90,294 right in that case. The reference can look perfectly steady while the signal I care about is changing.

Both columns use 12.5% more measurement windows than a fixed reading without checks. All these counts come from repeated trials of four patterns in a simulation. I haven’t measured a physical board.

[Read R160.19b](https://github.com/pablosousa7/TRHC/releases/tag/R160.19b) · [Readout comparisons](phase-balance.csv)

## Earlier study · Four simulated spins

I tried a chain of four electron spins and a second layout with two pairs working side by side. They do different jobs. A spacing that helped the chain made it harder to keep the pairs independent.

I tested the reader with four repeatable phase patterns supplied in software. These results describe the two-pair simulation. They belong to a separate test from the bridge example below.

| Readout test | Original | Revised |
|:--|--:|--:|
| Phase patterns identified correctly | 131,054 / 131,072 | 131,054 / 131,072 |
| Average measurement windows per decision | 16,384 | 9,995.31 |
| Correct with an early 20% loss of light, changing exposure order | 89,445 / 131,072 | 131,038 / 131,072 |
| Correct with the loss tied to one setting, changing exposure order | 89,229 / 131,072 | 89,229 / 131,072 |

The first two rows compare fixed and adaptive measurements. The last two compare exposure orders using the same adaptive rule. The trials repeat four patterns under 16 conditions in one numerical model. Window counts leave out repositioning, resets and communication.

[Read R160.19a](https://github.com/pablosousa7/TRHC/releases/tag/R160.19a) · [Readout counts](readout.csv)

## Earlier work · The bridge demonstration

For a science fair demonstration, I put a bridge in the simulation. The board has to decide whether to send a visitor across or take the long way around. A bad reading can waste a trip. It can also send someone across a closed bridge. I count those mistakes separately.

## Same cases, different revisions

I replayed the same 47,040 cases. The second check in 18e corrected 411 detours from 18d and introduced one. The test set had already informed development by then.

| Readout | Detours when open | Crossings when closed |
|:--|--:|--:|
| [R160.18c](https://github.com/pablosousa7/TRHC/releases/tag/R160.18c) | 475 / 6,720 | 0 / 40,320 |
| [R160.18d](https://github.com/pablosousa7/TRHC/releases/tag/R160.18d) | 435 / 6,720 | 0 / 40,320 |
| [R160.18e](https://github.com/pablosousa7/TRHC/releases/tag/R160.18e) | 25 / 6,720 | 0 / 40,320 |

## When several things go wrong at once

I kept the rule I chose after a run at 3% light loss. I tried it at 9% and 13% with fresh random seeds at the same eight test positions. Here are the two runs combined.

| Readout | Detours when open | Crossings when closed |
|:--|--:|--:|
| [R160.18d](https://github.com/pablosousa7/TRHC/releases/tag/R160.18d) | 1,153 / 4,608 | 19 / 27,648 |
| [R160.18e](https://github.com/pablosousa7/TRHC/releases/tag/R160.18e) | 294 / 4,608 | 0 / 27,648 |

The totals hide 43 cases where the change turned a correct decision into a detour. It also fixed 902. The zero in the last column only describes this sample. I use the [revision notes](CHANGELOG.md) to keep track of what went wrong as well as what improved.

## What I still need to measure

![Detail of the simplified board illustration](images/detail.jpg)

*Illustrative detail with approximate placement.*

The model assumes I can check the light without taking much away from the main reading. It also treats the two sources of measurement noise as independent once the amount of light is known. Both assumptions need a bench test.

If you’ve worked with optical spin readout, what would you measure first when both signals dim together? I’d welcome a [discussion in Issues](https://github.com/pablosousa7/TRHC/issues).

## About these releases

I’m using the tags to document changes to the simulated readout. The first three entries reconstruct the project history from my test records. The board hasn’t been fabricated. The earlier numbers describe decisions in a route demonstration. They don’t measure qubit fidelity or the speed of a quantum processor.

[Aggregate counts in CSV](results.csv) · [Release history](https://github.com/pablosousa7/TRHC/releases)
