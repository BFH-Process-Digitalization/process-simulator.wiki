# Credits and licences

Process Simulator is built on these open source projects:

- [bpmn-js](https://github.com/bpmn-io/bpmn-js) and [diagram-js](https://github.com/bpmn-io/diagram-js) by [bpmn.io](https://bpmn.io) / Camunda Services GmbH: the BPMN modeler and diagram rendering. Licensed under the bpmn.io licence (MIT with the condition that the bpmn.io watermark stays visible).
- [bpmn-moddle](https://github.com/bpmn-io/bpmn-moddle) and [moddle](https://github.com/bpmn-io/moddle) (MIT): reading and writing BPMN 2.0 XML.
- [React](https://github.com/facebook/react) (MIT): the user interface.
- [fflate](https://github.com/101arrowz/fflate) (MIT): creating Excel reports in the browser.
- [@xmldom/xmldom](https://github.com/xmldom/xmldom) (MIT): XML parsing for the simulation engine.
- [Camunda Modeler](https://github.com/camunda/camunda-modeler) (MIT): the plugin uses its documented [plugin interface](https://docs.camunda.io/docs/components/modeler/desktop-modeler/plugins/). The plugin does not include Camunda Modeler code.
- Built and tested with [Vite](https://github.com/vitejs/vite), [TypeScript](https://github.com/microsoft/TypeScript), [Vitest](https://github.com/vitest-dev/vitest) and [ESLint](https://github.com/eslint/eslint) (MIT / Apache-2.0). These tools are not part of the published app.

[THIRD_PARTY_NOTICES.md](https://github.com/BFH-Process-Digitalization/process-simulator/blob/main/THIRD_PARTY_NOTICES.md) lists every package that ends up in the web app or the plugin, including indirect dependencies, with its version, licence and full licence text. It is also published next to the app and included in the plugin download. Regenerate it with `npm run notices` after changing dependencies.
