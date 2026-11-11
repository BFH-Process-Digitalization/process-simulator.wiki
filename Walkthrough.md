The walkthrough uses the built-in example, a small coffee shop: customers order and pay at the cashier, the barista prepares a basic or a special coffee, and the cashier hands the drink over.

1. [Open the example](#1-open-the-example)
2. [Set how often cases arrive](#2-set-how-often-cases-arrive)
3. [Set times and roles for tasks](#3-set-times-and-roles-for-tasks)
4. [Set branch probabilities](#4-set-branch-probabilities)
5. [People, costs and working hours](#5-people-costs-and-working-hours)
6. [Create a scenario](#6-create-a-scenario)
7. [Run the simulation and read the results](#7-run-the-simulation-and-read-the-results)
8. [Watch the playback](#8-watch-the-playback)
9. [Compare scenarios](#9-compare-scenarios)
10. [Save, export and import](#10-save-export-and-import)

## 1. Open the example

The app opens with the coffee shop example. To get it back later, click **Example** in the top bar. **New** starts with an empty diagram, **Open .bpmn** loads a file from your computer.

The screen has three parts:

- **Top bar:** file name, save status and file buttons.
- **Scenario bar:** the Baseline and all scenarios, plus **Run all** and **Run simulation**.
- **Diagram and side panel:** the BPMN model on the left. The side panel on the right shows the settings for whatever you click on.

Each task shows a small label with its average time and role, for example `2 min · Cashier`. Each outgoing path of a gateway shows its share, for example `70 %`. Click on an empty part of the diagram to get back to the settings of the whole process.

![Opening the example and clicking through the model](images/01-model.gif)

You can edit the diagram like in any BPMN modeler: drag elements from the palette on the left, connect them, double-click to rename. The simulator picks up every change right away.

## 2. Set how often cases arrive

Click on an empty part of the diagram. Under **Demand** you set:

- **New cases arrive:** the time between two arrivals. For customers who come independently of each other, use an **Exponential distribution** with the average gap as the **Mean**. The coffee shop uses a mean of 5 minutes, so on average one customer every 5 minutes.
- **Simulate:** either **a number of cases** or **a period of time**. The example simulates 8 hours of arrivals, so one working day.
- **First case arrives:** start date and time of the simulated day.

Below each time setting, a short line explains what the values mean, for example "Typically 3.42 min; 9 in 10 runs between 13.5 s and 14.9 min".

![Setting the arrival distribution and the simulated period](images/02-arrivals.gif)

## 3. Set times and roles for tasks

Click a task. In the side panel you set:

- **Done by:** the role that does the task. Cases wait in a queue when everyone in this role is busy. "Nobody" means the task is automated and never waits.
- **Working time:** a distribution and a unit. A **Normal distribution** takes a **Mean** and a **Standard deviation**, for example 2.5 minutes with a standard deviation of 0.5 minutes. **Fixed** means the task always takes exactly that long.
- **Fixed cost per run** and **Revenue per run:** money per execution of the task, for example CHF 6 for a special coffee.
- **Queue limit:** "Cases always wait their turn", or "Cases leave when more than … wait". With a limit of 5, a customer who finds more than 5 people waiting leaves without being served.

![Setting the working time, revenue and queue limit of tasks](images/03-task.gif)

Events work the same way: click a timer or message event to set how long it waits, or an attached (boundary) event to set when it fires.

## 4. Set branch probabilities

Click an exclusive gateway (or one of its outgoing flows) and move the sliders. The shares always add up to 100 %: moving one slider adjusts the others. In the example, 70 % of the customers order a basic coffee and 30 % a special one. The diagram labels update while you drag.

For inclusive gateways each path gets its own probability, since several paths can be taken at once. Parallel gateways need no settings: every path is taken.

![Dragging the branch probability slider](images/04-gateway.gif)

## 5. People, costs and working hours

With nothing selected, scroll down to **People and systems**. Each role has:

- **People:** how many work in this role at the same time. Use **+** and **−**.
- **Cost / h:** the hourly cost of one person. It is used for the staff cost in the results.
- **Works:** the working hours of the role.

**+ Add role** adds a new role. Under **Working hours** you define timetables, for example "Office hours (Mon-Fri 9-17)" or "Around the clock (24/7)". Outside working hours, work on a task pauses and cases wait.

![Changing headcount, cost and working hours](images/05-resources.gif)

Further down, **Statistics** lets you leave out the first and last cases as warm-up, and set the **Currency** and **Random seed** (see [Reference](Reference)).

## 6. Create a scenario

Click **+ New scenario**. The new scenario starts as a copy of the scenario you are on, and its name is ready to type over. Then change only what is different, for example one more cashier.

- The tab shows how many values differ from the Baseline, for example "1 change".
- Every changed field is highlighted and has a **reset** link that sets it back to the Baseline value.
- Double-click a tab to rename it. Click **×** to delete a scenario.
- Changes to the Baseline carry over to all scenarios, except for the values a scenario has changed itself.

![Creating a scenario with a second cashier](images/06-scenario.gif)

The example comes with four scenarios: customers every 3 minutes, a second barista, a 50/50 product mix, and every 3 minutes plus a second barista.

## 7. Run the simulation and read the results

Click **Run simulation**. The diagram now shows results:

- Tasks are coloured by how long cases wait in front of them: the darker the orange, the longer the wait.
- The label under each task shows the average waiting time and the longest queue, for example `waits 8.57 min · queue up to 6`.

The results panel below the diagram shows:

- **Key figures:** cycle time (average and 90 % within), waiting time, working time, cost per case and throughput. On a scenario, each figure also shows the change compared with the Baseline.
- **Left without service:** cases that left because of a queue limit.
- **Revenue per hour, staff cost per hour, revenue minus staff cost.**
- **Where cases wait:** waiting and working time per task, with the number of runs.
- **By path:** share, cycle time and waiting time for each path through the process, for example basic against special coffee.
- **How busy people are:** utilisation per role. Over 85 % is marked, because queues grow quickly from there.
- **Cycle time distribution:** a histogram of all cycle times.

To change the height of the results panel, drag the small handle on its top edge up or down. Double-click the handle to go back to the default height. **Hide results** folds the panel away and **Show results** brings it back. The app remembers the height and whether the panel is open. When you change a setting, the results are marked "out of date" until you run again.

![Running the simulation, resizing and hiding the results panel](images/07-run.gif)

## 8. Watch the playback

After a run, the bar below the diagram replays the simulated day:

- **▶** plays and pauses, the slider jumps to any moment, **Reset** goes back to the start.
- The speed menu sets how much simulated time passes per second, from 1 hour to 1 week per second.
- Blue dots move along the flows. A dot inside a task is a case being worked on.
- Small stacked symbols above a task are cases waiting in its queue, with the count next to them when the queue gets longer.
- The clock shows the simulated time and how many cases are being worked on and waiting.

![Playback with moving tokens and queues](images/08-playback.gif)

The playback shows the actual simulated cases, so a queue you see in the playback is a queue that happened in the run.

## 9. Compare scenarios

Click **Run all** to simulate the Baseline and every scenario with the same random seed. Then scroll to **Scenarios side by side** in the results. For each scenario you see cycle time, waiting time, cost per case, throughput, cases that left, revenue per hour and the utilisation of every role, for example `46 % × 2` (46 % busy, 2 people). Changes against the Baseline are shown in green or red.

![Running all scenarios and comparing them](images/09-compare.gif)

A single run is one random day. To see how much the results vary, run again with a few different random seeds.

## 10. Save, export and import

- **Saving:** every change is stored in your browser immediately. The top bar shows "Saved in browser". Reloading the page brings back your model and all scenarios. If the browser storage is full, the top bar says so.
- **Export .bpmn:** downloads one standard BPMN 2.0 file with the model, the Baseline settings and all scenarios. Use it to keep your work, move it to another computer or hand it in. Open it again with **Open .bpmn**. Other BPMN tools open the file as a normal model.
- **Results export:** at the bottom of the results, **Results (CSV)** downloads the key figures of all scenarios. **Event log (CSV)** and **Event log (XES)** download every simulated case with its activities and times, for process mining tools such as ProM, Disco or Celonis.
