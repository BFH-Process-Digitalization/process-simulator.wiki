# People and working hours

Tasks wait when everyone who can do them is busy. Roles tell the simulator who does what, how many there are and when they work.

---

## Set up roles

With nothing selected, scroll to **People and systems**.

<img src="images/people-panel.png" alt="Role settings" width="380">

| | Setting | What it means |
|---|---|---|
| **1** | Name | The role, for example Cashier or Claims handler. Lane names are suggested as roles. |
| **2** | People | How many people of this role work at the same time. Use **+** and **−**. |
| **3** | Cost / h | Hourly cost of one person. Used for the staff cost in the results. |
| **4** | Works | The working-hours calendar of this role. |
| **5** | Working hours | Opens the list of calendars. |

**+ Add role** adds a role. Assign it to tasks under **Done by** in the [task settings](Tasks).

---

## Working hours

<img src="images/working-hours.png" alt="Working hours" width="380">

A calendar says on which days and between which times a role works, for example "Office hours (Mon-Fri 9-17)" or "Around the clock (24/7)". Outside working hours nobody starts a new task and work in progress pauses until the next shift. Cases keep arriving, so queues can build up overnight.

---

## Statistics

<img src="images/statistics-panel.png" alt="Statistics settings" width="380">

| | Setting | What it means |
|---|---|---|
| **1** | Runs per scenario | How many times each scenario is simulated (default 10 for a new scenario). Run *i* of every scenario uses the same random numbers. |
| **2** | Warm-up | Hours at the start that are left out of the statistics, so an empty shop filling up does not count. |
| **3** | Currency | Used for all money figures. |
| **4** | Random seed | The starting point for all random draws. Same seed, same result. |

Details: [Statistics](Statistics).

Why warm-up and seeds matter: [Concepts](Concepts#one-run-is-one-random-day).

---

## Good to know

> **Tip:** Staff cost counts paid time, busy or not. A second person halves waiting but doubles staff cost; the [results](Results#money) show both.

> **Pitfall:** A role with 0 people never starts its tasks. Cases wait until the run ends.

---

**Previous:** [Branch probabilities](Branches) · **Next:** [Scenarios](Scenarios)
