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

Sampled times are never negative.

## Random seed

The random seed is the starting point for all random draws: arrival gaps, task times and which path a case takes. The same seed always gives the same result, so differences between scenarios come from your changes and not from luck. A different seed gives a different random day.

## Supported BPMN elements

- Tasks of all types, embedded subprocesses, multi-instance tasks (parallel and sequential) and loops.
- Exclusive, parallel, inclusive, event-based and complex gateways.
- Start and end events, timer and message catch events, terminate, error and link events.
- Interrupting and non-interrupting boundary events (timer, error, message and others).
- Pools and lanes. Lane names are used to suggest roles.
