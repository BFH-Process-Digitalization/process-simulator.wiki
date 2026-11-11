# Getting started

Process Simulator shows how a business process behaves over time: how long cases wait, how busy people are, and what changes when you add staff or change demand. It runs in the browser and needs no installation or account.

**You need:** a recent browser (Chrome, Edge, Firefox or Safari). Optional: a BPMN 2.0 model (`.bpmn`) from any modelling tool.

**Time:** 5 minutes to your first result.

---

## The screen at a glance

![The main screen with numbered areas](images/overview.png)

| | Area | What it does |
|---|---|---|
| **1** | File name | Name used when you export. Changes are saved in the browser automatically. |
| **2** | File buttons | **Example** opens the coffee shop exercise. **New**, **Open .bpmn** and **Export .bpmn** work with files. |
| **3** | Model / Simulate | Switches between drawing the diagram and simulating it. See below. |
| **4** | Scenario tabs | **Baseline** is your process as it is today. Every other tab is a what-if variant. |
| **5** | Run buttons | **Run simulation** runs the selected scenario. **Run all** runs every scenario for comparison. |
| **6** | Diagram | Click any task, gateway or event to set its times and probabilities. |
| **7** | Settings panel | Shows the settings of whatever you selected. With nothing selected: demand, simulated period, people and statistics. |

---

## Two modes: Model and Simulate

![Model mode with the BPMN palette](images/model-mode.png)

| | | |
|---|---|---|
| **1** | Palette | Only in **Model**: standard BPMN tools to add tasks, gateways, events, pools and lanes. |
| **2** | Mode switch | **Model** to draw, **Simulate** to set times and run. The app remembers your choice. |
| **3** | Panel | In Model mode the panel explains what to do next. |

In **Simulate** the diagram is locked, so you cannot move or delete elements by accident while you set times. You can still click elements to select them. Switch back to **Model** at any time; your simulation settings stay.

---

## Your first simulation

1. Open the app. The first time, it opens the **coffee shop example** with a baseline and four scenarios.
2. Make sure **Simulate** is selected and click **Run simulation**.
3. The results panel opens at the bottom. The diagram is coloured by how long cases wait, and the playback bar appears below the diagram.
4. Press **▶** to watch the simulated day.
5. Click **Run all** and scroll to **Scenarios side by side** to compare all variants.

The next pages explain how to set the simulation up for your own process.

---

## How a simulation works

The simulator creates cases (customers, orders, claims...) at the start event and moves each case through the diagram:

- At a **task**, the case waits until a person of the right role is free, then the task takes a random amount of time.
- At a **gateway**, the case takes a branch according to the probabilities you set.
- At the **end event**, the case is finished and its times are recorded.

Times are random within the limits you set, as in reality. The same scenario with the same random seed always gives the same result, so differences between scenarios come from your changes, not from chance. The theory behind it is explained in [Concepts](Concepts).

---

## Good to know

> **Tip:** Your work is saved in this browser only. Use **Export .bpmn** to keep a copy, send it to someone, or open it on another computer.

> **Tip:** Any BPMN 2.0 file opens, whatever tool it was drawn in. Tasks without settings get rough default times; check them before you trust the results.

> **Note:** Clicking **Example** or **New** replaces the open model. Export first if you want to keep it.

---

**Next:** [Arrivals and demand](Arrivals)
