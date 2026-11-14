# Tasks and working times

Every task needs two things to be simulated: **who does it** and **how long it takes**. Together they decide where queues form.

---

## Read a task at a glance

<img src="images/task-label.png" alt="A task with its label" width="222">

**1** The label below each task shows its average working time and who does it. It updates as you change the settings, so you can check the whole process without clicking through every task.

---

## Set up a task

Click a task in the diagram. Its settings appear in the panel on the right.

<img src="images/task-panel.png" alt="Task settings" width="380">

| | Setting | What it means |
|---|---|---|
| **1** | Done by | The role that does the task, with the number of people in brackets. Choose **Nobody** for automated steps; these never wait. |
| **2** | Working time | How long one run of the task takes. Choose a distribution, a unit and its values. The line below shows the typical value and the range 9 in 10 runs fall into. |
| **3** | Value for the customer | Lean classification for the [value stream](Value-stream): value-adding, business value-adding, or waste. Leave unclassified if you do not use the value stream. |
| **4** | Cost / Revenue per run | Money spent or earned each time the task runs, e.g. material cost or the price of a drink. |
| **5** | Queue limit | What happens when the queue is long. **Cases always wait their turn**, or **Cases leave when more than ... wait**, e.g. customers who walk out. |

---

## Choose a distribution

The maths behind each distribution is explained in [Concepts](Concepts#distributions).

Real work never takes exactly the same time. A distribution describes how much it varies.

| Distribution | Use it when | You enter |
|---|---|---|
| **Normal** | The task usually takes about the same time, with small variation in both directions. Most manual tasks. | Mean, standard deviation |
| **Exponential** | Most runs are short, a few are very long. Typical for gaps between arrivals. | Mean |
| **Triangular** | You only know the fastest, the usual and the slowest time, e.g. from an interview. | Minimum, most likely, maximum |
| **Uniform** | Any time between two limits is equally likely. | Minimum, maximum |
| **Log-normal** / **Gamma** | Times are skewed: never below zero, sometimes much longer. Common in service and repair work. | Mean, standard deviation |
| **Fixed** | A machine or a rule sets the time exactly. | Value |

> **Rule of thumb:** with a normal distribution, about 2 in 3 runs fall within one standard deviation of the mean. "2 min, sometimes 1.5 or 2.5" means mean 2 and standard deviation 0.5.

---

## Good to know

> **Tip:** Times are never negative. If a normal distribution would give a negative value, the simulator draws again.

> **Tip:** A task waits only when everyone in its role is busy. To see the effect of more staff, change the number of people, not the working time. See [People and working hours](People-and-working-hours).

> **Pitfall:** In a scenario, settings that differ from the baseline are marked **changed**. Click the mark to go back to the baseline value.

---

**Previous:** [Arrivals and demand](Arrivals) · **Next:** [Branch probabilities](Branches)
