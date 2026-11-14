# Comparing and reports

**Run all** simulates the Baseline and every scenario with the same random seed. The results panel then shows them side by side, and the report puts the comparison into Excel or PDF.

---

## Scenarios side by side

Click **Run all**, then scroll to **Scenarios side by side** at the bottom of the results.

![Scenarios side by side](images/compare.png)

| | | What it shows |
|---|---|---|
| **1** | Group | Figures are grouped: **Output**, **Time**, **People** and **Money**. |
| **2** | Worse | Red: worse than the Baseline. |
| **3** | Better | Green: better than the Baseline. Grey changes are neither good nor bad, for example a different working time. |
| **4** | Selected | The scenario you are on is highlighted. |

**How changes are shown:** most figures show the change in percent of the Baseline. Counts (cases, people) show the difference, for example `+26`. Money figures whose Baseline is zero or negative also show the difference, for example `+CHF 96.96`, because a percentage of a negative number is meaningless.

**What is significant:** with more than one run per scenario, changes come from a paired comparison over the replications (run *i* of the scenario against run *i* of the Baseline, same random numbers on both sides). A change whose 95 % interval still contains zero is marked **n.s.** (not significant). See [Statistics](Statistics).

---

## Export a report

<img src="images/exports.png" alt="Export buttons" width="560">

| | Format | Contents |
|---|---|---|
| **1** | Report (Excel) | One workbook with four sheets: **Comparison** (all scenarios side by side, same figures as above), **People** (per role and scenario: people, busy %, busy and paid hours, staff cost), **Activities** (waiting and working time per task and scenario) and **Paths**. Numbers are real numbers, ready for charts and pivot tables. |
| **2** | Report (PDF) | Opens the print dialog. Choose **Save as PDF**. The first page compares all scenarios; then each scenario gets its own page with summary, people, where cases wait, paths and money. |

The other buttons export **Results (CSV)** and the simulated event log as **CSV** or **XES** for process mining tools such as ProM, Disco or Celonis.

<img src="images/report-pdf-1.png" alt="PDF report, comparison page" width="380"> <img src="images/report-pdf-2.png" alt="PDF report, scenario page" width="380">

---

## Good to know

> **Tip:** The report contains the scenarios of the last **Run all**. Run all again after changing settings.

> **Tip:** Everything is created in your browser. No data is uploaded.

---

**Previous:** [Playback](Playback) · **Next:** [Value stream](Value-stream)
