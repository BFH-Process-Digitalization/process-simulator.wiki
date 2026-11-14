# Camunda Modeler plugin

The simulator is also available as a plugin for the desktop [Camunda Modeler](https://camunda.com/download/modeler/) (version 5). It adds a **Simulation** button to every BPMN diagram, with the same settings, scenarios, results, reports and playback as the web app.

![The simulator inside Camunda Modeler](images/camunda-plugin.png)

---

## Install

1. Download [process-simulator-camunda-plugin.zip](https://bfh-process-digitalization.github.io/process-simulator/process-simulator-camunda-plugin.zip) and unzip it. You get a folder called `process-simulator`.
2. Move that folder into the `resources/plugins` folder of Camunda Modeler. Create the folder if it does not exist:

   | System | Folder |
   |---|---|
   | Windows | `%APPDATA%\camunda-modeler\resources\plugins` |
   | macOS | `~/Library/Application Support/camunda-modeler/resources/plugins` |
   | Linux | `~/.config/camunda-modeler/resources/plugins` |

3. Restart Camunda Modeler. **Plugins** in the menu bar now lists "Process Simulator".

To update, replace the folder with the new download and restart.

---

## Use

1. Open a BPMN diagram and click **Simulation** at the top of the canvas.
2. Click elements to set their times, as in the web app. While the Simulation panel is open, the diagram is locked, just like Simulate mode in the web app.
3. Click **Run simulation** or **Run all**. Results, the report buttons and playback work as described in [Results](Results), [Comparing and reports](Comparing-and-reports) and [Playback](Playback).
4. Click **Close simulation** to edit the diagram again.

Scenarios are saved inside the `.bpmn` file when you save in Camunda Modeler (Ctrl+S), and setting changes can be undone with Ctrl+Z. The same file opens in the web app with all scenarios, and the other way round.

---

## Good to know

> **Tip:** On a small screen, close the Camunda properties panel on the right to give the results more room. In narrow panels the result blocks are stacked.

> **Pitfall:** If "Process Simulator" does not appear under **Plugins**, check that the path is `.../resources/plugins/process-simulator/index.js`, not a folder inside a folder.

---

**Previous:** [Files](Files) · **Next:** [Command line](Command-line)
