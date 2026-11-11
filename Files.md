# Files

Your work is saved in the browser as you go. Files are for keeping a copy, handing work in and moving between computers or tools.

---

## Saving and opening

| Button | What it does |
|---|---|
| (automatic) | Every change is stored in this browser right away. The top bar shows **Saved in browser**. |
| **Export .bpmn** | Downloads one standard BPMN 2.0 file with the diagram, the Baseline settings and all scenarios. |
| **Open .bpmn** | Opens a BPMN 2.0 file from your computer. Replaces the open model. |
| **New** | Starts with an empty diagram. |
| **Example** | Opens the coffee shop exercise. |

The simulation settings are stored inside the `.bpmn` file as a BPMN extension. Other BPMN tools open the file as a normal model and keep or ignore the extension; the [Camunda Modeler plugin](Camunda-Modeler-plugin) reads and writes it too.

---

## Opening models from other tools

Any BPMN 2.0 file opens. Tasks without simulation settings get rough default times and no role; set them before trusting the results. Lane names are offered as roles.

---

## Exporting results

Reports and event logs are exported from the results panel: see [Comparing and reports](Comparing-and-reports#export-a-report).

---

## Good to know

> **Tip:** Browser storage is per browser and per computer. Clearing the browser data deletes it. Export important work.

> **Pitfall:** If the browser storage is full, the top bar says so and changes are no longer saved. Export, then remove old data.

---

**Previous:** [Concepts](Concepts) · **Next:** [Camunda Modeler plugin](Camunda-Modeler-plugin)
