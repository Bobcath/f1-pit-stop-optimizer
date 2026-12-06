# F1 Pit-Stop Strategy Optimizer

**In Fulfillment of the Requirement in DS 170 – Introduction to Artificial Intelligence**  

## Overview

This project uses historical Formula 1 data to recommend when a driver should make a pit stop and which tyre compound to use. The objective is to minimize estimated total race time while satisfying the model's tyre and race constraints.

The system combines heuristic search and an expert system. Expert rules guide Beam Search by adjusting the ranking of candidate strategies based on tyre performance, remaining race distance, and pit-stop cost.

Three methods are compared:

- **Baseline:** a fixed one-stop strategy that pits halfway through the race.
- **Beam Search + Expert System:** the proposed intelligent system.
- **Exhaustive DFS:** explores feasible strategies to establish the model's optimum when the search finishes within its state limit.

## Project files

```text
F1-Pit-Stop-Strategy-Optimizer/
├── F1_Pit_Stop_Strategy_Optimizer.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/                         # Cached OpenF1 JSON responses
```

The `data/` folder is created automatically when historical records are downloaded. Keep the cached data with the notebook for offline reproduction.

## Installation

Use a local desktop Python environment with Tkinter and a Jupyter notebook editor, such as VS Code with the Python and Jupyter extensions. The notebook metadata records Python 3.14.3; other Python versions have not been independently verified here. A browser-only or headless environment is not suitable for the Tkinter pop-up.

Open a terminal in the project folder and install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Check that Tkinter is available:

```bash
python -m tkinter
```

A small test window should open. Close it before proceeding. If Tkinter is missing, install a Python distribution or operating-system package that includes Tk support. Tkinter is not a pip dependency.

## Running the notebook

1. Open the project folder in VS Code and open `F1_Pit_Stop_Strategy_Optimizer.ipynb`.
2. Select the Python kernel in which the dependencies were installed.
3. Click **Run All**. The desktop race setup window opens in Section 2.
4. Choose a season and click **Load races**. Choose a dry Grand Prix, then click **Load drivers**.
5. Select a driver from the eligible finishers. Lapped finishers are included; drivers who did not finish, did not start, or were disqualified are excluded.
6. Leave the advanced settings unchanged for an initial run, or adjust them as needed.
7. Click **Run Optimization**. The notebook continues with the analysis, visualizations, and evaluation.
8. Save the executed notebook to retain the displayed results. To change selections, rerun the setup cell in Section 2.4 and the subsequent analysis cells.

### Default advanced settings

| Setting | Suggested value |
|---|---:|
| Beam width | 40 |
| Maximum pit stops | 2 |
| Maximum tyre age | 40 laps |
| Pit loss | Use historical pit loss |
| DFS expansion limit | 2,000,000 |

These are configurable model assumptions, not universal Formula 1 rules.

## Data source and reproducibility

Historical records are obtained from the [OpenF1 API](https://openf1.org/docs/), including meetings, sessions, drivers, session results, laps, tyre stints, pit stops, and race-control records. The system fits a linear lap-time model for each dry tyre compound with sufficient clean observations from the selected driver. Historical pit-lane duration is used as a proxy for pit-stop time loss.

The first online run requires internet access. Original API responses are stored in `data/` and reused in subsequent runs. Only these OpenF1 records are saved automatically; results and charts are displayed in the notebook.

To reproduce the saved example, select **2025**, **Austin (United States Grand Prix)** and **HAM (Lewis Hamilton)** using the same advanced settings as the original run. With a complete cache, enable **Offline only (use cached data)** before loading races. If a required record is missing, disable offline mode and download the missing data. Runtime can vary by machine and run.

## Evaluation

The notebook compares all three methods using estimated race time, optimality gap, states expanded, runtime, feasibility and generated strategies. The optimality gap is reported only when Exhaustive DFS completes and establishes a feasible optimum.

The evaluation includes three normal scenarios and twelve failure or stress scenarios covering infeasible constraints, unsupported inputs, limited search and model mismatch. These controlled tests use the historical calibration over a modeled distance of up to 24 laps; they are not separate observed races. The main comparison uses the full completed race distance. Internal expert-rule checks are also retained.

## Limitations

- The optimizer supports dry races only and requires sufficient historical observations for at least two compounds.
- Tyre compounds not calibrated from the selected driver's data are excluded.
- Linear degradation does not isolate tyre wear from fuel load, traffic, or track evolution; negative fitted slopes are clipped to zero.
- Historical pit-lane duration is an approximation of net pit-stop time loss.
- Beam Search does not guarantee optimality. A capped Exhaustive DFS run cannot establish an exact optimum.
- Unexpected weather, safety cars and nonlinear degradation are not predicted by the main model. The system is an educational decision-support tool, not a replacement for professional race engineers.

## Reference

OpenF1 API | Real-time and historical Formula 1 data. (2026). <https://openf1.org/docs/>
