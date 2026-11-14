# Command line

The simulation engine also runs without a browser, for batch experiments and reproducible pipelines. Build it once:

```bash
npm run build:cli
```

This produces `dist-cli/procsim.mjs` (a single file, only needs Node.js). `npm run procsim` is a shortcut for `node dist-cli/procsim.mjs`.

---

## Usage

```
Process Simulator command line

  procsim scenarios <model.bpmn>
  procsim run <model.bpmn> [options]
  procsim prosimos <model.bpmn> [--scenario <id> | --params <file.json>] [--out <params.json>]

Options for run:
  --scenario <id|all>   scenario stored in the model (default: all)
  --params <file.json>  scenario as JSON instead of the stored ones
  --prosimos <file.json> scenario from Prosimos parameters (e.g. discovered by Simod)
  --start <ISO date>    first arrival, with --prosimos
  --reps <n>            replications per scenario (default: the scenario's setting, else 1)
  --seed <n>            base seed (replication i uses a seed derived from it)
  --cases <n>           number of cases
  --warmup <seconds>    leave out cases arriving before this time
  --rng keyed|single    random numbers per case and source (default) or one stream
  --activities          also write per-activity and per-resource numbers
  --max-events <n>      event safety cap per run (default 3000000)
  --out <file.jsonl>    write to a file instead of standard output
```

`scenarios` lists the scenarios stored in the model file. `run` simulates them; `prosimos` exports a scenario as parameter JSON for the [Prosimos](https://github.com/AutomatedProcessImprovement/Prosimos) simulator.

## The JSON record

`run` writes one JSON line per run (JSON Lines) to standard output or `--out`:

| Field | Contents |
|---|---|
| `tool`, `version` | `process-simulator` and the version of the CLI. |
| `model`, `modelHash` | The model file and a hash of it. |
| `scenario`, `scenarioName`, `scenarioHash` | Scenario id, name and a hash of its parameters. |
| `replication`, `seed`, `rng` | Run index, the seed of this run and the random-number mode. |
| `casesStarted` | Cases that arrived. |
| `wallMs` | Wall-clock time of the run. |
| `metrics` | The result numbers: `cycle`, `waiting`, `processing`, `cost`, `revenue`, `throughputPerHour`/`PerDay`, `casesCompleted`, `casesBalked`, `wip`, `pce`, the lead-time split `flow.*` (va, bva, rework, nva, none, wait), `util.<resource>` per role and `wait.`/`work.<element>` per activity. |
| `warnings` | Anything notable, e.g. the event cap stopping a run or cases that never finished. |
| `activities`, `resources` | With `--activities`: per-activity counts, waiting and processing, and per-resource utilisation. |

## Prosimos export and import

- `procsim prosimos model.bpmn --out params.json` writes the scenario as Prosimos parameters. Features Prosimos cannot express are listed on standard error.
- `procsim run model.bpmn --prosimos params.json --start 2024-01-01T09:00:00Z` imports Prosimos parameters, for example a model discovered by [Simod](https://github.com/AutomatedProcessImprovement/Simod). The engine has one role and one duration distribution per activity, so imports are approximated: roles sharing an activity are pooled, a role keeps its most common calendar and per-resource durations are merged into one gamma with the same mean and variance. Every approximation is reported as a note on standard error.

---

**Previous:** [Camunda Modeler plugin](Camunda-Modeler-plugin) · **Next:** [Reference](Reference)
