# Results

After **Run simulation**, the results panel opens below the diagram and the diagram itself shows where cases wait. The panel is grouped by question: how did it go, where is the time lost, how busy are people, and what does it cost.

---

## On the diagram

![Diagram after a run](images/diagram-heat.png)

Tasks are coloured by how long cases wait in front of them: the darker the orange, the longer the wait. The label under each task shows the average wait and the longest queue, for example `waits 8.57 min · queue up to 6`.

---

## The results panel

![The results panel](images/results.png)

| | | What it shows |
|---|---|---|
| **1** | Handle | Drag to change the height of the panel. Double-click to reset. |
| **2** | Hide results | Folds the panel away. The app remembers height and state. |
| **3** | Summary | Cases served and throughput, average cycle time and the time 90 % of cases stay within, average waiting time and its share of the cycle time. |
| **4** | Biggest bottleneck | The task where cases wait longest, with its role and how busy that role is. Click to select the task in the diagram. |
| **5** | Time and bottlenecks | Where the cycle time goes. |
| **6** | People | How busy each role is and what it costs. |
| **7** | Money | Revenue, staff cost and cost per case. |

On a scenario, the summary shows the change compared with the Baseline. When you change a setting, the results are marked out of date until you run again.

---

## Time and bottlenecks

<img src="images/results-time.png" alt="Time and bottlenecks" width="560">

| | | What it shows |
|---|---|---|
| **1** | Waiting vs. working | The average case: red is time spent waiting, blue is time being worked on. |
| **2** | Where cases wait | Waiting and working time per task, with the role and the number of runs. |
| **3** | Bottleneck | The task with the longest wait is shown in bold. |
| **4** | By path | Share, cycle time and waiting time for each way through the process. |
| **5** | Cycle time distribution | How cycle times spread, from the fastest to the slowest case. |

---

## People

<img src="images/results-people.png" alt="People" width="460">

| | | What it shows |
|---|---|---|
| **1** | Busy | Share of paid working time spent on cases. Above 85 % it turns red: queues grow quickly from there. |
| **2** | Busy hours | Hours spent working on cases. |
| **3** | Staff cost | Cost of all paid hours, busy or not. |
| **4** | Total | All roles together. |

Why 85 %: see [utilisation](Concepts#utilisation) and [queues near 100 %](Concepts#why-queues-explode-near-100-).

---

## Money

<img src="images/results-money.png" alt="Money" width="460">

Revenue comes from the **Revenue per run** of tasks, staff cost from **Cost / h** of the roles. **Revenue minus staff cost** is a simple margin; it ignores rent, material and everything else not modelled. **Cost per case** adds the cost of working time and fixed costs per run.

---

## Good to know

> **Tip:** Start with the summary, then the bottleneck. If one role is close to 100 % busy, adding people there helps far more than anywhere else.

> **Pitfall:** One run is one random day. Before you draw conclusions from small differences, see [Concepts](Concepts#one-run-is-one-random-day).

---

**Previous:** [Scenarios](Scenarios) · **Next:** [Playback](Playback)
