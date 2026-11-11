# Concepts

A short guide to the ideas behind the simulator, with the coffee shop example as a running case: one cashier, one barista, a customer every 5 minutes on average.

- [Distributions](#distributions)
- [Arrivals and the Poisson process](#arrivals-and-the-poisson-process)
- [Work in progress and Little's Law](#work-in-progress-and-littles-law)
- [Utilisation](#utilisation)
- [Variability](#variability)
- [Why queues explode near 100 %](#why-queues-explode-near-100-)
- [One run is one random day](#one-run-is-one-random-day)

---

## Distributions

Real work never takes exactly the same time. A distribution describes which times are likely. Two numbers describe most of them: the **mean** $\mu$ (the average) and the **standard deviation** $\sigma$ (the typical distance from the average).

| Distribution | Shape | Mean and spread | Use it for |
|---|---|---|---|
| **Normal** | Symmetric bell around the mean | About 68 % of values within $\mu \pm \sigma$, 95 % within $\mu \pm 2\sigma$ | Manual tasks that take about the same time, with small variation both ways |
| **Exponential** | Many short values, few very long ones | $\sigma = \mu$ | Time between independent arrivals; sometimes service on demand |
| **Triangular** | Rises from minimum $a$ to most likely $c$, falls to maximum $b$ | $\mu = (a + b + c) / 3$ | Estimates from interviews: fastest, usual, slowest |
| **Uniform** | Every value between $a$ and $b$ equally likely | $\mu = (a+b)/2$, $\sigma = (b-a)/\sqrt{12}$ | You only know the limits |
| **Log-normal** | Never below zero, long tail to the right | Set by $\mu$ and $\sigma$ | Service, repair and approval times: usually short, sometimes much longer |
| **Gamma** | Like log-normal, slightly shorter tail | Set by $\mu$ and $\sigma$ | Service times; sums of several steps |
| **Fixed** | One value | $\sigma = 0$ | Machines, timers, rules |

Sampled times are never negative. If a normal distribution would give a negative value, the simulator draws again.

**Example:** "Taking an order takes 2 minutes, sometimes 1.5, sometimes 2.5" is a normal distribution with $\mu = 2$ min and $\sigma = 0.5$ min.

---

## Arrivals and the Poisson process

You enter the **time between arrivals**. Its inverse is the **arrival rate** $\lambda$:

```math
\lambda = \frac{1}{\text{mean time between arrivals}}
```

A mean gap of 5 minutes means $\lambda = 12$ cases per hour.

When the gaps are **exponential**, the arrivals form a **Poisson process**. Two properties make it the standard model for customers, calls and orders:

1. **No memory.** The chance that the next customer comes in the next minute is the same whether the last one came 10 seconds or 10 minutes ago. Customers do not coordinate.
2. **Poisson counts.** The number of arrivals $N$ in a period of length $t$ follows a Poisson distribution with mean $\lambda t$ and standard deviation $\sqrt{\lambda t}$.

**Example:** in 8 hours the coffee shop expects $\lambda t = 12 \times 8 = 96$ customers, with a standard deviation of $\sqrt{96} \approx 10$. A day with 101 customers, as in the example run, is completely normal; 9 in 10 days fall between about 80 and 112.

Arrivals by appointment, in batches or on a fixed schedule are not Poisson. Model them with a **Fixed** or **Uniform** gap.

---

## Work in progress and Little's Law

**Work in progress (WIP)** is the number of cases in the process at a moment: being worked on plus waiting. The player shows it live, for example "2 working · 9 waiting" means a WIP of 11.

**Little's Law** links the averages of three figures in any stable process:

```math
L = \lambda \times W
```

| | | Coffee shop, Baseline run |
|---|---|---|
| $L$ | Average WIP | ? |
| $\lambda$ | Throughput (cases per hour) | 12.2 per hour |
| $W$ | Average cycle time | 19 min = 0.317 h |

So on average $L = 12.2 \times 0.317 \approx 3.9$ customers are in the shop. The same law works for parts of the process: with an average wait of 11.9 min, about $12.2 \times 11.9 / 60 \approx 2.4$ customers are waiting at any moment.

Little's Law needs no assumptions about distributions. It is a quick check of any result, and a lever: to halve cycle time at the same throughput, you have to halve WIP.

---

## Utilisation

**Utilisation** $\rho$ is the share of available time a role spends working:

```math
\rho = \frac{\lambda \times \text{average work per case}}{\text{number of people}}
```

**Example, barista:** 70 % basic coffee at 3 min, 30 % special coffee at 5 min gives $0.7 \times 3 + 0.3 \times 5 = 3.6$ min of work per customer. At 12 customers per hour that is 43.2 minutes of work per hour, so $\rho = 72\,\%$. The run shows 74 %, because that random day had a few more customers.

| Scenario | Barista work per hour | People | $\rho$ |
|---|---|---|---|
| Baseline | 12 × 3.6 = 43 min | 1 | 72 % |
| Second barista | 43 min | 2 | 36 % |
| Customers every 3 min | 20 × 3.6 = 72 min | 1 | **120 %** |

At 120 % the barista cannot keep up: the queue grows all day. In the run, the queue limit makes customers leave instead (41 of them), so the reported busy share stays below 100 %. In the results, **Busy** is this utilisation, measured.

---

## Variability

The **coefficient of variation** compares spread to the mean:

```math
c = \frac{\sigma}{\mu}
```

| | $c$ |
|---|---|
| Fixed time | 0 |
| Normal, 2 min ± 0.5 min | 0.25 |
| Exponential (random arrivals) | 1 |
| Log-normal with a long tail | often above 1 |

Variability creates waiting even when there is enough capacity on average: sometimes three customers arrive within a minute, sometimes nobody for fifteen. A queue forms in the busy minutes and the lost time in the quiet ones cannot be recovered.

---

## Why queues explode near 100 %

For a single server, **Kingman's formula** approximates the average waiting time:

```math
W_q \approx \underbrace{\frac{\rho}{1-\rho}}_{\text{utilisation}} \times \underbrace{\frac{c_a^2 + c_s^2}{2}}_{\text{variability}} \times \underbrace{t_s}_{\text{work time}}
```

with $c_a$ and $c_s$ the variation of arrivals and work times and $t_s$ the average work time. The first factor dominates:

| $\rho$ | 50 % | 70 % | 80 % | 90 % | 95 % | 99 % |
|---|---|---|---|---|---|---|
| $\rho / (1-\rho)$ | 1 | 2.3 | 4 | 9 | 19 | 99 |

Going from 80 % to 90 % busy more than doubles the wait; from 90 % to 95 % doubles it again. That is why the results mark roles above 85 %. Lower variability (more standard work, appointments) shrinks the second factor and lets a process run busier with the same waiting time. With several people per role the numbers differ, but the shape of the curve is the same.

---

## One run is one random day

A simulation run draws random arrivals and times. Another seed gives another day with different numbers.

- **Same seed for all scenarios.** Run all uses the same seed, so all scenarios see the same customers. Differences come from your changes ("common random numbers").
- **Several seeds for conclusions.** Run the comparison with 5 to 10 different seeds (Statistics, Random seed) and look at the range. A difference that changes sign between seeds is not a reliable result.
- **Warm-up.** A simulated day starts with an empty shop, so the first customers wait less than usual. Leaving out the first and last cases removes this start-up effect when you want to study a typical busy period.
- **Long enough runs.** Near 100 % utilisation, waiting times depend strongly on how long you simulate. Above 100 % there is no stable average at all.

---

**Previous:** [Comparing and reports](Comparing-and-reports) · **Next:** [Files](Files)
