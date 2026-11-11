# Branch probabilities

At an exclusive or inclusive gateway, cases choose a path. You decide how often each path is taken.

---

## Read branches at a glance

<img src="images/branch-labels.png" alt="Branch labels on the diagram" width="300">

**1** Each outgoing path shows its share, for example `70 %`. The labels update while you drag the sliders.

---

## Set the probabilities

Click a gateway or one of its outgoing flows.

<img src="images/branch-panel.png" alt="Branch settings" width="380">

| | | What it means |
|---|---|---|
| **1** | Gateway | The gateway you are editing. |
| **2** | Path | The name of the outgoing flow, or of the element it leads to. |
| **3** | Slider | Drag to change the share of this path. |
| **4** | Share | The current share in percent. |

At an **exclusive gateway** the shares always add up to 100 %: moving one slider adjusts the others. At an **inclusive gateway** each path has its own probability, because several paths can be taken at once. **Parallel gateways** need no settings: every path is taken.

---

## Good to know

> **Tip:** In a single run the actual split varies around your setting. With 70 / 30, a run of 100 cases might give 58 / 42; see **By path** in the [results](Results).

> **Tip:** Event-based gateways need no probabilities: the event that happens first wins.

---

**Previous:** [Tasks and working times](Tasks) · **Next:** [People and working hours](People-and-working-hours)
