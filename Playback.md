# Playback

Playback replays the simulated day on the diagram. It shows the actual simulated cases, so a queue you see in the playback is a queue that happened in the run.

![Playback](images/playback.gif)

---

## The player

![The player](images/player.png)

| | | What it does |
|---|---|---|
| **1** | Play / pause | Starts and stops the replay. |
| **2** | Timeline | Drag to jump to any moment of the run. |
| **3** | Clock | Simulated date and time, with how many cases are being worked on and how many wait. |
| **4** | Speed | How much simulated time passes per second. |
| **5** | Reset | Back to the start, results colours return. |

**Speeds:** Real time, 10 s, 1 min, 5 min, 15 min, 1 h, 8 h, 1 day and 1 week per second. The app picks a speed so the whole run takes about a minute. Choose a slower speed to follow single cases, a faster one for runs over weeks.

---

## Reading the diagram

![Queues during playback](images/queue-markers.png)

- **Blue dots** move along the flows. A dot inside a task is a case being worked on.
- **Figures above a task** are cases waiting in its queue, with the count next to them. Up to five figures are drawn.
- **Colour** shows how long the queue is: grey for 1 to 2 waiting, amber for 3 to 5, red (**1**) for 6 or more.

---

## Good to know

> **Tip:** Pause when a queue turns red and look at the clock. Queues that build at the same time every day point to a peak in demand or a gap in working hours.

> **Tip:** "2 working · 9 waiting" is the work in progress at that moment. See [WIP and Little's Law](Concepts#work-in-progress-and-littles-law).

---

**Previous:** [Results](Results) · **Next:** [Comparing and reports](Comparing-and-reports)
