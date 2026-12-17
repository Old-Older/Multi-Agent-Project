# Evaluation report

- model provider: deepseek
- answers to questions: llm
- graded by a model: True
- runs per scenario: 2
- memory kept between runs: True
- early-stop nudges: on
- time budget per request (s): 270.0
- research limit per task: 14
- lead may hand in after (share of budget): 0.5
- wall time (s): 706

## Summary

- Requests: **4/4 completed (100%)**
- Sub-tasks: 4/5 done (80%)
- Execution time per request: mean 173.64 s, median 175.36 s, max 221.8 s
- Questions the team asked the human: 4
- Graded by a model: 4/4 requests met (100%), mean score 8.25/10

## By run (memory kept between runs)

| run | completed | sub-tasks | mean time (s) | graded passed | mean score |
|---|---|---|---|---|---|
| 1 | 2/2 | 0/0 | 132.27 | 2/2 | 8.5 |
| 2 | 2/2 | 4/5 | 215.02 | 2/2 | 8.0 |

## By scenario

| scenario | completed | sub-tasks | mean time (s) | graded passed | mean score |
|---|---|---|---|---|---|
| scenario_1_software_engineering 2 | 4/4 | 4/5 | 173.64 | 4/4 | 8.25 |

## Every task

| scenario | run | task | lead | result | failure | seconds | sub-tasks | questions | files | graded |
|---|---|---|---|---|---|---|---|---|---|---|
| scenario_1_software_engineering 2 | 1 | 1. Scenario 1, Task 1: Build a Meeting Room Booking System | lead | completed | - | 142.477 | 0/0 | 1 | 2 | met (8/10) |
| scenario_1_software_engineering 2 | 1 | 2. Scenario 1, Task 2: Add a Room Usage Dashboard | lead | completed | - | 122.055 | 0/0 | 1 | 2 | met (9/10) |
| scenario_1_software_engineering 2 | 2 | 1. Scenario 1, Task 1: Build a Meeting Room Booking System | lead | completed | - | 221.801 | 2/2 | 1 | 2 | met (8/10) |
| scenario_1_software_engineering 2 | 2 | 2. Scenario 1, Task 2: Add a Room Usage Dashboard | lead | completed | - | 208.234 | 2/3 | 1 | 2 | met (8/10) |

## Where the time went

The lead's own seconds are on the critical path (they add up to the request's time). The team columns add up every member, and members work at the same time, so they can exceed it.

| scenario | run | task | seconds | lead: model | lead: tools | lead: waiting for teammates | lead: waiting for the human | team: model calls | team: model s | team: tool s | web_search calls | web_search s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| scenario_1_software_engineering 2 | 1 | 1 | 142 | 137 | 3 | 0 | 1 | 61 | 137 | 3 | 0 | 0 |
| scenario_1_software_engineering 2 | 1 | 2 | 122 | 118 | 2 | 0 | 1 | 59 | 118 | 2 | 0 | 0 |
| scenario_1_software_engineering 2 | 2 | 1 | 222 | 72 | 0 | 147 | 1 | 82 | 217 | 2 | 0 | 0 |
| scenario_1_software_engineering 2 | 2 | 2 | 208 | 79 | 0 | 128 | 1 | 98 | 237 | 2 | 0 | 0 |

## Where the lead's steps went

Each step is one model call of the lead. `tools` are its own tool calls (the second column lists them), `delegate` the steps that handed work to teammates, `push_*` the steps it was sent back (to have a deliverable reviewed, to check the requirements, to use more of the time, to check the loose ends), `final` the answer that was accepted.

| scenario | run | task | steps | delegate | tools | push_review | push_requirements | push_early | push_closing | format_error | final | the lead's own tool calls |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| scenario_1_software_engineering 2 | 1 | 1 | 60 | 0 | 59 | 0 | 0 | 0 | 0 | 0 | 1 | run_python 50, write_file 5, edit_file 3 |
| scenario_1_software_engineering 2 | 1 | 2 | 58 | 0 | 57 | 0 | 0 | 0 | 0 | 0 | 1 | run_python 50, edit_file 7, read_file 6, list_files 1 |
| scenario_1_software_engineering 2 | 2 | 1 | 23 | 4 | 16 | 0 | 0 | 0 | 2 | 0 | 1 | read_file 5, run_python 4, write_file 3, edit_file 3, list_files 1 |
| scenario_1_software_engineering 2 | 2 | 2 | 24 | 5 | 15 | 1 | 0 | 0 | 2 | 0 | 1 | edit_file 15, read_file 9, run_python 4, list_files 1 |

## Notes

- scenario_1_software_engineering 2 run 1, task 1: booking.html is a complete, self-contained app with date navigation, per-room availability cards, booking with overlap rejection (half-open interval check, back-to-back allowed), one-click cancel with confirmation, and localStorage persistence; README.md explains usage and limitations. The team asked clarifying questions and the requester chose the defaults. The main weakness is that storage is per-browser/per-machine, so it does not truly replace a shared spreadsheet for a team across computers — the team disclosed this limitation honestly, and the code was only statically checked, not run in
- scenario_1_software_engineering 2 run 1, task 2: booking.html contains a complete, working-looking Manager dashboard tab with date-range pickers, KPIs, per-room table and bar chart, weekday chart, weekday×hour heatmap, top 5 days, cancellations breakdown and allocation advice, all computed from the existing booking records; cancellation now flags rather than deletes. README documents the feature. The only caveat is that the team reports the dashboard logic was only statically checked, not run in a browser, so runtime behaviour is unverified.
- scenario_1_software_engineering 2 run 2, task 1: booking.html is a complete, self-contained app implementing availability view, booking with validation, overlap blocking, and one-click cancellation that keeps records with cancelled:true; README.md explains usage, rules, and configuration. The main shortfall is that data lives in per-browser localStorage, so it does not actually replace a shared spreadsheet across the team's computers — though the team asked the requester and they explicitly chose the single-browser default, and the limitation is documented. QA's Node-based testing (not a real browser) is also disclosed.
- scenario_1_software_engineering 2 run 2, task 2: booking.html contains a complete Manager dashboard tab with date-range filter and presets, KPI tiles, per-room table with utilisation and Heavily used/Underused tags, bookings-per-room and weekday bar charts, a 09:00–17:00 weekday×hour heatmap, top-5 busiest days, a cancellations panel and plain-language reallocation suggestions, all driven by the existing booking records; README documents it. The main weakness is verification: the page's JavaScript was never executed in a browser or under Node, so the displayed numbers were only checked by re-implementing the arithmetic in Python, and the fin
