# Troubleshooting

| Problem | Cause and fix |
|---|---|
| I cannot move, add or delete elements. | You are in **Simulate** mode, where the diagram is locked. Switch to **Model** in the top bar. In the Camunda plugin, click **Close simulation**. |
| The palette on the left is missing. | Same: it only shows in **Model** mode. |
| Results are marked out of date. | A setting changed after the run. Click **Run simulation** or **Run all** again. |
| A queue grows all day and never empties. | The role is overloaded: more work arrives than people can do. Check [utilisation](Concepts#utilisation); add people, shorten the work or lower demand. |
| A task never has a queue. | Its **Done by** is **Nobody**. Automated steps never wait. |
| Many cases left without service. | A **Queue limit** is set on a task. Cases that find more waiting customers leave. |
| Results differ a little between runs with different seeds. | That is randomness. See [one run is one random day](Concepts#one-run-is-one-random-day). |
| The comparison table is missing. | It needs at least two scenarios run together. Click **Run all**. |
| The PDF report has no colours. | Turn on **Background graphics** in the print dialog. |
| The print dialog shows the app instead of the report. | Wait a second after clicking **Report (PDF)**; the report loads first. In Safari, allow the page to print when asked. |
| My model is gone after clearing the browser. | Browser storage was deleted. Open your last exported `.bpmn` file. Export regularly. |
| The plugin does not appear in Camunda Modeler. | See [Camunda Modeler plugin](Camunda-Modeler-plugin#good-to-know). |

---

**Previous:** [Reference](Reference) · **Back to** [Home](Home)
