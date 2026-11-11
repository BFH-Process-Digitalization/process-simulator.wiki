# Arrivals and demand

Demand decides everything else: how many cases come in, and when. Set it once for the whole process.

---

## Set up demand

Click an empty part of the diagram. The panel shows the settings of the whole process.

<img src="images/arrivals-panel.png" alt="Demand settings" width="380">

| | Setting | What it means |
|---|---|---|
| **1** | New cases arrive | The **time between two arrivals**, as a distribution. For customers who come independently of each other, use an **Exponential distribution** with the average gap as the **Mean**. |
| **2** | Simulate | **a period of time** (for example 8 hours of arrivals, one working day) or **a number of cases**. Cases that arrived in the period are still finished after it ends. |
| **3** | First case arrives | Date and time the simulation starts. Together with working hours, it decides whether the first cases meet a closed or an open shop. |

The line under the distribution translates it into plain words, for example "Typically 3.42 min; 9 in 10 runs between 13.5 s and 14.9 min".

---

## Time between arrivals, or arrival rate?

The app asks for the **time between arrivals**. Many textbooks and managers talk about the **arrival rate** instead. They are two views of the same thing:

| You know | Enter as mean time between arrivals |
|---|---|
| 12 customers per hour | 60 / 12 = **5 min** |
| 200 orders per 8-hour day | 480 / 200 = **2.4 min** |
| 1 claim every 20 minutes | **20 min** |

With an exponential distribution, the arrivals form a **Poisson process**: the number of cases in any hour follows a Poisson distribution, and an arrival is just as likely in any minute, whatever happened before. This fits customers, calls and orders that come independently. It does not fit arrivals by appointment or in batches; for those, use a **Fixed** or **Uniform** gap. Details and formulas: [Concepts](Concepts#arrivals-and-the-poisson-process).

---

## Good to know

> **Tip:** Random arrivals are lumpy. With one customer every 5 minutes on average, the coffee shop gets about 96 customers in 8 hours, but anything between about 80 and 112 is a normal day.

> **Tip:** To test a busier day, create a [scenario](Scenarios) with a shorter time between arrivals instead of changing the Baseline.

> **Pitfall:** If the demand is higher than your people can handle, queues grow until the end of the run. The results then depend on how long you simulate. See [utilisation](Concepts#utilisation).

---

**Previous:** [Getting started](Getting-started) · **Next:** [Tasks and working times](Tasks)
