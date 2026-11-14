# Statistics

How the numbers are produced: replications, confidence intervals, paired comparisons and the random numbers behind them.

---

## Replications

The **Runs per scenario** field (Statistics section of the right-hand panel, 1 to 200) sets how often each scenario is simulated. New scenarios default to 10 runs; one run is also fine and simply gives no interval.

Every run is an independent replication with its own seed, derived from the scenario's seed and the run index. The results you see average all runs; the animation, event log and path details are those of the first run.

## Confidence intervals

Averages over replications come with a **95 % confidence interval** (a Student-t interval over the per-run values, shown as ± next to the figure). With a single run there is no interval.

## Paired differences

In the side-by-side comparison, each scenario is shown next to the baseline with the change for every figure. The change is the confidence interval of the *paired differences*: run *i* of the scenario minus run *i* of the baseline. When that interval contains zero the change is marked **n.s.** (not significant) instead of pretending a direction.

## Common random numbers

The simulator draws every random number from a stream that is keyed to **the random source, the case and the visit**: the first draw of "Preparing Basic Coffee" for case 17 is the same in every scenario, and so is the fifth visit of case 3 to a loop. Replication *i* of every scenario uses the same base seed, so the same customers arrive at the same times and take the same paths wherever the scenario does not change them.

That keeps comparisons fair (this is the classic *common random numbers* technique) and shrinks the paired intervals: noise cancels because both sides see the same draws. A structural change can still desynchronise the pairing: if a scenario makes a case visit a step a different number of times (a new loop, a rerouted branch), the streams for that case no longer line up draw for draw. The effect is honest noise, not a bug: the comparisons remain valid, only less sharp.

The command line exposes the same choice: `--rng keyed` (default, per-source streams) or `--rng single` (one stream for everything).

## Warm-up and trimming

- **Warm-up** (Statistics section, hours): cases that arrive before the warm-up point are left out of the statistics, so the figures describe steady state rather than an empty system starting up.
- **Leave out first and last ... % of cases** (shown when a scenario has this set): drops that share of the first- and last-arriving finished cases from the statistics.

## When a run ends

Arrivals stop when the requested number of cases has arrived (or the simulated period ends), then the run continues until every arrived case has finished. A run can only stop early through the **event safety cap** (3 000 000 events by default, `--max-events` on the command line): it then reports a warning to check for endless loops. Cases that can never finish, for example waiting at a gateway that never receives all its branches, are also reported as a warning.

---

**Previous:** [Value stream](Value-stream) · **Next:** [Concepts](Concepts)
