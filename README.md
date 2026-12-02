# AI skill for exploring/analyzing data

Data explorer is a skill for AI agents to inspect schemas, summarize data, filter and join files, and export results with SQL. It works with CSV, Parquet, NDJSON, and Arrow IPC files from any project.

It's based on the brand new [Polars CLI](https://github.com/pola-rs/polars/tree/main/crates/polars-cli), that lets AI agents explore data in a very fast and concise way.

<br>

## Install

```bash
npx skills add y-sunflower/data-explorer-skill
```

<br>

## Use

Ask your agent something like:

> Count the average per country in data.csv

or, more narrowly:

> Use $data-explorer and tell me the core patterns in data.csv
