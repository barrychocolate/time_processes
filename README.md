# Timing Utilities for Data Processing

## Overview

This project provides a lightweight set of utilities to measure, track, and persist execution times for different processes in a data pipeline.

It is particularly useful for:
- Profiling ETL pipelines
- Monitoring performance of data transformations
- Benchmarking different approaches
- Logging execution times for audit or optimisation

---

## Features

- Simple start/stop timer functions
- Named process tracking
- Automatic logging of elapsed time
- Storage of timing results in memory
- Optional persistence to disk (pickle format)
- Reusable across multiple workflows

---

## Project Structure

```
project/
│
├── timing_utils.py
├── example_workflow.py
├── data/
└── README.md
```

---

## Installation

This project assumes you are using Python 3.10+ and uses `uv` for environment and dependency management.

### Create the project environment

```bash
uv venv
```

### Activate the virtual environment

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
uv add pandas datetime
```

If setting up from an existing project:

```bash
uv sync
```

---

## Running the Project

```bash
Open the timing_processes notebook
```

---

## Usage

```python
start_timer("Load data")

# your processes
df = pd.read_parquet("data/companies.parquet")

end_timer()

# Display the timing results
print(time_df)
```

---

## Saving Timing Results

```python
save_time()
```

---

## Notes

- Uses `time.perf_counter()` for accurate timing
