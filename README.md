# AI skill for exploring/analyzing data

Data Explorer is a skill for AI agents to inspect schemas, summarize data, filter and join files, and export results with SQL. It uses the standalone Polars CLI to work with CSV, Parquet, NDJSON, and Arrow IPC files from any project, with no Python runtime or Polars library dependency.

<br>

## Install

```bash
npx skills add y-sunflower/data-explorer
```

<br>

## Use

Ask your agent something like:

> Count the average per country in data.csv

or, more narrowly:

> Use $data-explorer and tell me the core patterns in data.csv
