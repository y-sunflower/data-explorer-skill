---
name: data-explorer
description: Use to inspect, profile, filter, aggregate, or join CSV, Parquet, NDJSON, and Arrow IPC files. Explore, query, and export data files from any project with the standalone Polars SQL CLI, regardless of the project's language or dependencies.
---

# Polars CLI

Use the standalone `polars` binary to query data files from any project. It needs no Python runtime, project-level Polars dependency, or database server. Install with `uv tool install polars-cli` or download the platform binary. Flags and output may change between releases. Check `polars --version` and `polars --help`.

## Current support

- **Input files.** Parquet (`.parquet`), CSV (`.csv`), newline-delimited JSON (`.ndjson`, `.jsonl`), and Arrow IPC (`.ipc`, `.arrow`, `.feather`). Read TSV with `read_csv` and a tab separator.
- **Input locations.** Local files and globs, HTTP(S), S3-compatible storage including AWS S3, Azure storage, Google Cloud Storage, and public Hugging Face repositories (`hf://`).
- **Cloud credentials.** Supported methods include environment credentials, AWS profiles with SSO and `credential_process`, Google Application Default Credentials, and machine or container identities. Azure CLI login, AWS roles that prompt for MFA, and passing `storage_options` in SQL are unsupported.
- **Output.** `--format` accepts `preview`, `table`, `csv`, `ndjson`, `parquet`, and `arrow-stream`. SQL `COPY` can write directly to files.
- **Unsupported inputs.** JSON arrays, Excel workbooks, direct database connections, Delta Lake and Iceberg tables, and data catalogs. Scanning the underlying files of Delta Lake or Iceberg tables can include deleted rows.
- **Execution.** The CLI runs SQL in batch mode. Version 0.10.0 has no interactive shell.

[Upstream 0.10.0 CLI documentation](https://github.com/pola-rs/polars/blob/polars-cli-0.10.0/crates/polars-cli/README.md)

## Core principles

- Pass SQL with `-c`, run a script with `-f`, or pipe SQL to stdin. A script runs semicolon-separated statements in one session and stops at the first error.
- Query a file as a table with `FROM 'path.parquet'`. Keep globs inside SQL quotes so Polars expands them. Polars infers the format from the extension. Use `read_csv`, `read_parquet`, `read_ndjson`, or `read_ipc` when you need reader options. Double-quote SQL identifiers such as `"Order ID"`.
- Start with `DESCRIBE` and a small `LIMIT`. Select the columns you need and filter in SQL. Use `ORDER BY` before `LIMIT` for top-N results, with a tie-breaker when order matters. Inspect the plan with `EXPLAIN`.
- Use the default `preview` for exploration. It shows up to 10 rows and 8 columns and can stop the final query early, leaving later errors undiscovered. Use an explicit `COUNT(*)` for an exact row count. Prefer `--format csv` or `ndjson` for complete text output. `--format table` holds the full result in memory.
- Check the exit status before using an export. Results go to stdout and errors go to stderr. For `--format parquet` or `arrow-stream`, redirect stdout to a file or pipe and make the final statement the only one that returns rows. Use `COPY (...) TO 'output.parquet'` to write directly from SQL. Use `--read-only` to block file writes from SQL during exploration.

## Examples

Inspect the schema and sample rows.

```sh
polars -c "DESCRIBE 'orders.parquet'"
polars -c "SELECT * FROM 'orders.parquet' LIMIT 5"
```

```text
column_name  column_type
order_id     BIGINT
customer_id  BIGINT
region       VARCHAR
amount       BIGINT
status       VARCHAR

shape: (3, 5)
┌──────────┬─────────────┬────────┬────────┬─────────┐
│ order_id ┆ customer_id ┆ region ┆ amount ┆ status  │
│ ---      ┆ ---         ┆ ---    ┆ ---    ┆ ---     │
│ i64      ┆ i64         ┆ str    ┆ i64    ┆ str     │
╞══════════╪═════════════╪════════╪════════╪═════════╡
│ 1        ┆ 10          ┆ North  ┆ 20     ┆ paid    │
│ 2        ┆ 20          ┆ South  ┆ null   ┆ pending │
│ 3        ┆ 20          ┆ South  ┆ 40     ┆ paid    │
└──────────┴─────────────┴────────┴────────┴─────────┘
```

Set a CSV delimiter and count rows and missing values.

```sh
polars -c "SELECT COUNT(*) AS rows, COUNT(*) - COUNT(amount) AS missing_amount
           FROM read_csv('orders.csv', separator => ';')"
```

```text
shape: (1, 2)
┌──────┬────────────────┐
│ rows ┆ missing_amount │
│ ---  ┆ ---            │
│ i64  ┆ i64            │
╞══════╪════════════════╡
│ 3    ┆ 1              │
└──────┴────────────────┘
```

Rank regions by revenue across Parquet files.

```sh
polars -c "SELECT region, SUM(amount) AS revenue
           FROM 'orders/*.parquet'
           WHERE status = 'paid'
           GROUP BY region
           ORDER BY revenue DESC, region
           LIMIT 10"
```

```text
shape: (2, 2)
┌────────┬─────────┐
│ region ┆ revenue │
│ ---    ┆ ---     │
│ str    ┆ i64     │
╞════════╪═════════╡
│ South  ┆ 40      │
│ North  ┆ 20      │
└────────┴─────────┘
```

Join files with multiline SQL and export every result row as NDJSON.

```sh
polars --format ndjson <<'SQL' > paid_orders.ndjson
SELECT o.order_id, c.region, o.amount
FROM 'orders.parquet' AS o
JOIN 'customers.csv' AS c ON o.customer_id = c.customer_id
WHERE o.status = 'paid'
ORDER BY o.order_id;
SQL
```

Contents of `paid_orders.ndjson`.

```jsonl
{"order_id":1,"region":"North","amount":20}
{"order_id":3,"region":"South","amount":40}
```

Run a saved query and export it as CSV. In this example, `report.sql` contains `SELECT order_id, amount FROM 'orders.parquet' ORDER BY order_id;`.

```sh
polars -f report.sql --format csv > report.csv
```

Contents of `report.csv`.

```csv
order_id,amount
1,20
2,
3,40
```

Write a filtered Parquet file directly.

```sh
polars -c "COPY (SELECT order_id, amount FROM 'orders.parquet' WHERE status = 'paid')
           TO 'paid_orders.parquet'"
```

Rows in `paid_orders.parquet`, shown as CSV. A successful `COPY` writes the file silently.

```csv
order_id,amount
1,20
3,40
```

Find available SQL functions.

```sh
polars -c "SHOW FUNCTIONS LIKE '%date%'"
```

```text
shape: (9, 1)
┌──────────────┐
│ name         │
│ ---          │
│ str          │
╞══════════════╡
│ current_date │
│ date         │
│ date_diff    │
│ date_part    │
│ date_trunc   │
│ datediff     │
│ datetime     │
│ make_date    │
│ to_date      │
└──────────────┘
```
