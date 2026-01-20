# CPU Scheduling Algorithms Simulator

A browser-based playground for visualizing classic CPU scheduling strategies. Enter an arbitrary workload, switch between algorithms, and inspect how completion order, waiting time, and turnaround time change under each policy.

## Features

- **Interactive job builder** – Define any number of processes with arrival and burst times, remove rows inline, and keep default names like `P1`, `P2`, etc.
- **Algorithm picker** – Toggle between FCFS, non-preemptive SJF, preemptive SRTN, and Round Robin (with a configurable quantum) without leaving the page.
- **Validation helpers** – Guardrails prevent negative arrival times, zero burst durations, or missing quantum values before a run starts.
- **Metrics dashboard** – Auto-generated table lists start, finish, turnaround, and waiting times per job plus global averages.
- **Animated Gantt chart** – Color-coded bars, playback controls, adjustable speed, and a draggable time slider highlight context switches and idle periods.
- **Pure front-end stack** – Everything runs client-side using vanilla HTML/CSS/JavaScript; no builds or servers required.

## Project Layout

```
Project/
├── os.html        # UI shell, layout, and styling
├── js1.js         # UI logic, validation, rendering, animations
├── fcfs.js        # First-Come First-Serve implementation
├── sjf.js         # Shortest Job First (non-preemptive)
├── srtn.js        # Shortest Remaining Time Next (preemptive SJF)
└── rr.js          # Round Robin with arbitrary quantum
```

## Getting Started

1. **Clone or copy** this folder anywhere on your machine.
2. **Open `os.html`** in any modern browser (Chrome, Edge, Firefox, etc.). No web server is necessary because all dependencies are local files.
3. (Optional) Place a `bg.jpg` image next to `os.html` to replace the default textured background.

## Using the Simulator

1. **Define jobs**
   - Each row represents one process: Name, Arrival Time (≥ 0), and Burst Time (≥ 1).
   - Use *Add Job* to append more rows or the ❌ button to remove a row (at least one process must remain).
2. **Pick an algorithm**
   - FCFS, SJF, and SRTN run immediately.
   - Selecting Round Robin reveals the quantum input; enter any positive integer.
3. **Run Simulation**
   - Results appear in the panel below: a metrics table, average turnaround/waiting times, and the animated Gantt chart.
4. **Inspect the timeline**
   - Hit *Play* to animate execution, adjust playback speed (0.5×–4×), or drag the slider to scrub manually.
   - Hover over colored bars to read start/end markers and identify context switches.

## Algorithm Reference

| Algorithm | File | Notes |
|-----------|------|-------|
| FCFS | `fcfs.js` | Processes execute in arrival order; gaps appear if the CPU is idle until the next arrival. |
| SJF (non-preemptive) | `sjf.js` | Among arrived jobs, the shortest burst finishes completely before the next selection. |
| SRTN (preemptive SJF) | `srtn.js` | Always runs the job with the least *remaining* time; new arrivals can preempt the CPU mid-slice. |
| Round Robin | `rr.js` | Cycles through ready jobs for `quantum` units each, re-queuing unfinished jobs while tracking arrival-driven insertions. |

All algorithms return a shared shape: `{ jobs, timeline }`, where `jobs` stores per-process stats and `timeline` feeds the Gantt renderer.

## Job Object Schema

```json
{
  "id": 0,
  "name": "P1",
  "arrivalTime": 0,
  "burstTime": 5,
  "remainingTime": 5,
  "startTime": -1,
  "finishTime": 0,
  "turnaroundTime": 0,
  "waitingTime": 0,
  "finished": false
}
```

Fields are initialized inside `getJobsData()` in `js1.js` and updated by whichever scheduling function is invoked.

## Customization Tips

- **Styling** – Modify the inline `<style>` block inside `os.html` or move it into a dedicated CSS file if you prefer.
- **Animations** – `createAnimatedGanttChart()` in `js1.js` governs colors, playback controls, and rendering math; extend it to add tooltips or export features.
- **New algorithms** – Implement another strategy in its own `.js` file that returns `{ jobs, timeline }`, include it via `<script>` in `os.html`, and register a new button in the algorithm selector.
- **Data import/export** – Wrap `getJobsData()` to read from JSON, CSV, or API inputs if you want reproducible workloads.

## Troubleshooting

- **No output appears** – Ensure at least one job row exists and all numeric fields are valid integers (the error panel will explain what is wrong).
- **Round Robin disabled** – Enter a quantum ≥ 1; the *Run Simulation* button ignores RR when the quantum input is blank or invalid.
- **Background missing** – Either supply `bg.jpg` or adjust the `background-image` declaration in `os.html` to use a fallback color.

## Learn More

This project is intentionally framework-free, so it is well suited for demonstrating CPU scheduling concepts in lectures, lab assignments, or quick demos. Feel free to fork it and incorporate priorities, I/O bursts, or statistics such as CPU utilization to extend the simulator's teaching potential.
