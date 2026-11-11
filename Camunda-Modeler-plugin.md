The simulator is also available as a plugin for the desktop [Camunda Modeler](https://camunda.com/download/modeler/) (version 5). It adds a **Simulation** button to every BPMN diagram, with the same settings, scenarios, results and playback as the web app.

![The simulator inside Camunda Modeler](images/camunda-plugin.png)

**Install:**

1. Download [process-simulator-camunda-plugin.zip](https://bitsparkcode.github.io/process-simulator/process-simulator-camunda-plugin.zip) and unzip it. You get a folder called `process-simulator`.
2. Move that folder into the `resources/plugins` folder of Camunda Modeler. Create the folder if it does not exist:
   - Windows: `%APPDATA%\camunda-modeler\resources\plugins`
   - macOS: `~/Library/Application Support/camunda-modeler/resources/plugins`
   - Linux: `~/.config/camunda-modeler/resources/plugins`
3. Restart Camunda Modeler. **Plugins** in the menu bar now lists "Process Simulator".

**Use:** open a BPMN diagram and click **Simulation** at the top of the canvas. Click elements to set their times, as in the web app. Scenarios are saved inside the .bpmn file when you save in Camunda Modeler (Ctrl+S), and changes can be undone with Ctrl+Z. The same file opens in the web app with all scenarios, and the other way round.
