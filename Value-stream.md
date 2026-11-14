# Value stream

The **Value stream** tab in the results drawer turns the simulation into a lean value stream figure: how much of the lead time actually adds value, and where the rest goes.

![Value stream view of the coffee shop: lead time split into value-adding, business value-adding, waste and waiting, with the bottleneck marked](images/value-stream.png)

---

## Classify tasks

In **Simulate** mode, click a task in the diagram and set **Value for the customer**:

- **Value-adding**: the customer would pay for it.
- **Business value-adding**: needed, e.g. by law.
- **Waste**: could be removed.
- **Not classified** (the default): the step is simulated but not sorted into a class.

Tasks without a class count as *Not classified* work in the figures.

---

## The figures

| Figure | Meaning |
|---|---|
| Lead time | Average time a case spends in the process, start to end. |
| Value-adding | Average time per case spent on value-adding work. |
| Process cycle efficiency | The value-adding share of the lead time. Shown as `–` until at least one task is classified. |
| Waste incl. waiting | The share of the lead time that is waste, rework or waiting. |
| Parallel work off the critical path | Work done on parallel branches that finish before the longest one; it costs effort but does not lengthen the lead time. Shown only for models with parallel work. |

The **bar** below the figures splits the lead time into its parts: value-adding, business value-adding, rework, waste, unclassified work and waiting.

## How the split works

For every simulated case, the engine splits its time from arrival to end into classes:

- Every instant in which work is under way counts **once**, for the highest class present at that moment, in the order value-adding, business value-adding, rework, waste, unclassified. Parallel branches working at the same time therefore count once, not twice.
- A run of a step the case already completed counts as **rework**, whatever class the step has.
- Time without any work counts as **waiting**.

This is an elapsed-time share: it answers "how much of the lead time adds value?", not "how much of the effort adds value?". The work-content share (value-adding effort over all effort) is a different measure; the per-task table under Results lists the working and waiting time of every step separately.

It also differs from a classic, linear value stream map, which simply adds all activity times: with parallel work that sum is longer than the actual lead time. When the difference is large, a note under the figure shows the linear sum for comparison.

## Steps and stages

Under the bar, every step shows its class, its working time per run, its role and how busy the role is. Steps on alternative paths count by how often they run, so each figure is an average per case.

Steps that run at the same time for a case are stacked as **parallel branches** of one stage. The longest branch is marked *Critical path* and is the only one that adds to the lead time; the others show *Done ... earlier* (their slack).

The **upper line** under each step is its waiting time per case, the **lower line** its working time per case. The step with the most waiting is marked **Bottleneck**.

---

**Previous:** [Comparing and reports](Comparing-and-reports) · **Next:** [Statistics](Statistics)
