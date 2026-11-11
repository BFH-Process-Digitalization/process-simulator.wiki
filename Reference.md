# Reference

## Time distributions

| Distribution | Values | Typical use |
| --- | --- | --- |
| Exponential distribution | Mean | Time between independent arrivals |
| Normal distribution | Mean, standard deviation | Tasks that take about the same time, with some spread |
| Fixed | Duration | Tasks that always take the same time |
| Uniform distribution | Minimum, maximum | Every value in a range is equally likely |
| Triangular distribution | Minimum, most likely, maximum | Rough estimates from experts |
| Log-normal distribution | Mean, standard deviation | Tasks that are usually short but sometimes much longer |
| Gamma distribution | Mean, standard deviation | Similar to log-normal, often used for service times |

Sampled times are never negative. Formulas and examples: [Concepts](Concepts#distributions).

## Random seed

The random seed is the starting point for all random draws: arrival gaps, task times and which path a case takes. The same seed always gives the same result, so differences between scenarios come from your changes and not from luck. A different seed gives a different random day.

## Supported BPMN elements

- Tasks of all types, embedded subprocesses, multi-instance tasks (parallel and sequential) and loops.
- Exclusive, parallel, inclusive, event-based and complex gateways.
- Start and end events, timer and message catch events, terminate, error and link events.
- Interrupting and non-interrupting boundary events (timer, error, message and others).
- Pools and lanes. Lane names are used to suggest roles.

## Playback speeds

Real time, 10 s / s, 1 min / s, 5 min / s, 15 min / s, 1 h / s, 8 h / s, 1 day / s, 1 week / s. The default is the fastest speed at which the run still takes at least one minute.

## Queue markers

| Waiting cases | Colour |
|---|---|
| 1 to 2 | Grey |
| 3 to 5 | Amber |
| 6 or more | Red |

Up to five figures are drawn, followed by the count, for example `9 waiting`.

## Changes against the Baseline

| Figure | Shown as |
|---|---|
| Counts (cases, people) | Difference, for example `+26` |
| Money with a Baseline of zero or below | Difference, for example `+CHF 96.96` |
| Everything else | Percent of the Baseline, for example `−34 %` |

Green is better, red is worse, grey is neither. Utilisation above 85 % is shown in red.

## Report contents

| Excel sheet | Contents |
|---|---|
| Comparison | All figures of all scenarios, grouped by Output, Time, People and Money |
| People | Per scenario and role: people, busy %, busy hours, paid hours, staff cost, cost of busy time |
| Activities | Per scenario and task: runs, waiting, working, cost, revenue, cases that left |
| Paths | Per scenario and path: cases, share, cycle time, waiting, revenue |

---

**Previous:** [Camunda Modeler plugin](Camunda-Modeler-plugin) · **Next:** [Troubleshooting](Troubleshooting)
