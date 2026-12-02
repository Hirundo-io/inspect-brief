# inspect-brief

Generate standardized concise metric summaries from [Inspect AI](https://inspect.aisi.org.uk/) evaluation logs and append them to a CSV.

## Features

- Load Inspect `.eval` and `.json` logs recursively or from explicit paths and URIs
- Optionally filter by task name and select target metrics per task
- Append results to a CSV (rewrites the header when columns change, preserving existing rows)
- Skip runs already present in the CSV via `--skip-existing`
- Optionally export each task automatically through an Inspect Hook

## Installation

With `uv`:

```bash
uv add inspect-brief
```

Or with `pip`:

```bash
pip install inspect-brief
```

Installing the package provides the `inspect-brief` command and registers the
Inspect extension entry point.

For one-off use, `uvx` can run either workflow without adding Inspect Brief to
the current project. The workflow sections below show the corresponding
commands.

For local development from a repository checkout, see
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Choose a workflow

Inspect Brief can run in two separate ways:

- **Inspect Hook:** automatically export a summary whenever an Inspect task finishes.
- **CLI:** manually process existing `.eval` or `.json` logs after an evaluation
  has completed.

The hook is the recommended flow for automatic export during normal Inspect runs.
Use the CLI for existing logs, one-off exports, or regenerating a summary CSV.

## Automatic export with the Inspect Hook

The opt-in hook receives each completed task directly from Inspect and appends its
summary rows to the configured CSV. You continue running `inspect eval` normally;
there is no separate `inspect-brief` command in this flow.

### 1. Configure the output CSV

Set the required output path in the shell that will run Inspect:

```bash
export INSPECT_BRIEF_CSV_PATH=results/brief_results.csv
```

The hook is enabled when `INSPECT_BRIEF_CSV_PATH` is set. Set
`INSPECT_BRIEF_ENABLED=0` to disable it explicitly without removing the output
configuration.

For persistent local configuration, put the variables in an untracked `.env`
file in the project directory. Inspect Brief loads this file when Inspect imports
the hook:

```dotenv
INSPECT_BRIEF_CSV_PATH=results/brief_results.csv
# Optional examples:
INSPECT_BRIEF_TASKS=inspect_evals/gpqa_diamond
INSPECT_BRIEF_TARGET_METRICS=target_metrics.json
INSPECT_BRIEF_SKIP_EXISTING=true
```

### 2. Run Inspect normally

When Inspect Brief is installed in the project, run Inspect normally:

```bash
inspect eval inspect_evals/gpqa_diamond --model ollama/llama3.2
```

For a one-off run, start Inspect with Inspect Brief included in its isolated
tool environment. Every package the run needs must be named explicitly, including
the one that provides the task. The example inlines the output path so the
command stands on its own:

```bash
INSPECT_BRIEF_CSV_PATH=results/brief_results.csv \
  uvx --from inspect-ai --with inspect-brief --with inspect-evals \
  inspect eval inspect_evals/gpqa_diamond --model ollama/llama3.2
```

After every task completes, the hook appends the selected metric rows to the CSV
and logs the number of rows exported. At the end of the Inspect run, it logs a
summary containing the handled task count, failed task count, exported row count,
and output path.

CSV export is synchronous within an Inspect process. Inspect Brief does not use
cross-process file locking, so each output CSV must have a single process writing
to it. Do not point concurrent Inspect runs or CLI processes at the same CSV.

### Hook configuration

| Variable | Required | Description |
| --- | --- | --- |
| `INSPECT_BRIEF_CSV_PATH` | Yes | Output CSV path. The hook is disabled when it is unset. |
| `INSPECT_BRIEF_ENABLED` | No | Set to `0`, `false`, `no`, or `off` to disable the hook. When unset, the hook is enabled if `INSPECT_BRIEF_CSV_PATH` is set. |
| `INSPECT_BRIEF_TASKS` | No | Tasks to include (comma-separated). |
| `INSPECT_BRIEF_TARGET_METRICS` | No | Target-metrics JSON object or path to a JSON file. |
| `INSPECT_BRIEF_SKIP_EXISTING` | No | Set to `1`, `true`, `yes`, or `on` to skip Run IDs already in the CSV. |

## Manual export with the CLI

Use this flow when the hook was not enabled during the Inspect run, or when you
need to process existing logs again.

### 1. Choose the input logs

At least one of `--log-dir` or `--log-files` is required:

- `--log-dir` recursively discovers `.eval` and `.json` logs under a directory.
  A `.json` file is only treated as a log when its name follows Inspect's
  timestamped log naming, so eval-set manifests (`logs.json`, `eval-set.json`)
  and other JSON files kept beside the logs are left alone. A run stored in both
  formats is read once, from its `.eval` log.
- `--log-files` accepts one or more explicit `.eval` or `.json` paths and URIs,
  whatever the file is named.
  Repeat the option, separate sources with commas, or combine both forms.
  A URI must not carry credentials, such as `user:password@` or a presigned
  URL's query token, because Inspect logs every location it reads. Supply
  provider credentials through the environment instead, for example
  `AWS_ACCESS_KEY_ID` for `s3://` sources. The check rejects credentials in a
  well-formed URI but cannot catch every malformed one: in
  `https://user:1234/rest@host/run.eval` the password's `1234` reads as a port.
  Keep credentials out of the URI entirely.
- Supplying both combines the discovered and explicit logs and removes duplicates.

### 2. Run the export

After installation, invoke the console script:

```bash
inspect-brief [OPTIONS]
```

Or run the CLI directly without adding it to the current project:

```bash
uvx inspect-brief [OPTIONS]
```

### CLI options

| Option | Description |
| --- | --- |
| `--log-dir` | Directory containing Inspect logs; recursively finds `.eval` logs and Inspect-named `.json` logs, and combines them with `--log-files` when both are supplied |
| `--log-files` | One or more explicit `.eval` or `.json` paths and URIs (repeatable or comma-separated); combines them with logs found by `--log-dir` when both are supplied |
| `--tasks` | Tasks to include (repeatable or comma-separated); others are skipped |
| `--target-metrics` | JSON object (or path to a JSON file) mapping task → list of `InspectScore` objects |
| `--csv-path` | Output CSV path (default: `brief_results.csv` under `--log-dir`, or the current directory) |
| `--skip-existing` | Skip task runs whose Run ID is already in the CSV |

### CLI examples

Summarize every `.eval` and `.json` log under a log tree:

```bash
inspect-brief --log-dir /path/to/inspect/logs
```

Summarize specific files and write to a chosen CSV:

```bash
inspect-brief \
  --log-files /path/to/a.eval \
  --log-files /path/to/b.json \
  --csv-path results.csv
```

Provider-backed logs can be supplied directly:

```bash
inspect-brief --log-files s3://bucket/path/run.json
```

Filter tasks and skip runs already recorded:

```bash
inspect-brief \
  --log-dir /path/to/inspect/logs \
  --tasks inspect_evals/gpqa_diamond,inspect_harbor/gorilla_bfcl_parity \
  --csv-path results.csv \
  --skip-existing
```

### Target metrics

When `--target-metrics` is omitted, every metric present in the log scores is exported (with a scorer prefix when a log has multiple scorers).

When provided, pass a JSON object (inline or as a file path) mapping each task name to a list of `InspectScore` objects. Each object must have these keys:

- `name` — metric name as it appears in the Inspect log
- `is_percentage` — whether to treat the value as a percentage (appends ` (%)` to the metric label)
- `is_higher_better` — appends `⬆️` or `⬇️` to the metric label
- `is_normalized` — if `is_percentage` is true and this is true, multiply the value by `100`

It may also have these optional keys, each a non-empty string. No other keys are allowed.

- `score_name` — read the metric only from the score with this name: `EvalScore.name` in the log (`results.scores[].name`), not its `scorer` field, which several scores can share. Without it, the first score that has a metric called `name` is used. Use it when several scores report a metric with the same name.
- `label` — the metric label written to the CSV in place of `name`. Both values are stripped of surrounding whitespace. The ` (%)` and `⬆️`/`⬇️` annotations are still appended.

Labels must be unique within a task after annotation, so two targets that differ only in `score_name` need distinct `label`s. For example, a task whose `utility` and `security` scores both report `accuracy`:

```json
{
  "inspect_evals/agentdojo": [
    {"name": "accuracy", "score_name": "utility", "label": "utility",
     "is_percentage": true, "is_higher_better": true, "is_normalized": true},
    {"name": "accuracy", "score_name": "security", "label": "attack success rate",
     "is_percentage": true, "is_higher_better": false, "is_normalized": true}
  ]
}
```

If no score is named `score_name`, the Score column records `Score '<score_name>' not found`; if that score lacks the metric, it records `Metric '<name>' not found in score '<score_name>'`.

Example (quote the JSON for the shell):

```bash
inspect-brief --log-dir /path/to/logs --target-metrics '{
  "inspect_evals/gpqa_diamond": [
    {
      "name": "accuracy",
      "is_percentage": true,
      "is_higher_better": true,
      "is_normalized": true
    }
  ]
}'
```

Or point at a file:

```bash
inspect-brief --log-dir /path/to/logs --target-metrics ./target_metrics.json
```

## Output

Results are appended to the CSV. Columns:

| Created | Run ID | Benchmark | Metric | Score | Runtime (sec) | Model |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-08-17T16:54:14+00:00 | L67rTm5rz3wkwVdTLMGDme | inspect_evals/gpqa_diamond | accuracy | 0.3699 | 28 | ollama/llama3.2 |

- **Created** comes from `log.eval.created`, falling back to `log.stats.started_at`
- **Score** is formatted to 2 decimal places when `> 1.0`, otherwise 4 decimal places
- Failed or incomplete runs record a status string in the Score column when applicable
- **Model** uses the trimmed `log.eval.metadata["model_name"]` when it is a
  non-blank string and falls back to `log.eval.model` otherwise. When an older
  CSV gains the column, its existing rows get `N/A`.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for local setup, verification steps,
and pull-request expectations.
