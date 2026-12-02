# AI skill for exploring/analyzing data

Data explorer is a skill for AI agents to inspect schemas, summarize data, filter and join files, and export results with SQL. It works with CSV, Parquet, NDJSON, and Arrow IPC files from any project.

It's based on the brand new [Polars CLI](https://github.com/pola-rs/polars/tree/main/crates/polars-cli), that lets AI agents explore data in a very fast and concise way. This means:

- you don't need to have Python installed
- it works with most data files format
- queries are quite fast thanks to polars

<br>

## Installation

```bash
npx skills add y-sunflower/data-explorer-skill
```

You should also install the Polars CLI (with [uv](https://docs.astral.sh/uv/) ideally):

```bash
uv tool install polars-cli
```

<br>

## Use

Ask your agent something like:

> Count the average per country in data.csv

or, more narrowly:

> Use $data-explorer and tell me the core patterns in data.csv
