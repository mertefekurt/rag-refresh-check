# rag-refresh-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check rag-refresh-check`. This repository is archived.

Check RAG index refresh plans for stale documents and missing rebuild triggers.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `stale-refresh` | high | Index refresh is stale | Schedule rebuild |
| `missing-trigger` | medium | Rebuild trigger missing | Define rebuild trigger |
| `high-stale-docs` | low | Stale docs noted | Measure and reduce stale documents |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/rag-refresh-check.git
cd rag-refresh-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
last_refresh 2024 rebuild_trigger none stale_docs high
```

```bash
rag-refresh-check examples/sample.txt
```

```text
# rag-refresh-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `stale-refresh` in `line:1`: index refresh is stale
  - recommendation: schedule rebuild
- **medium** `missing-trigger` in `line:1`: rebuild trigger missing
  - recommendation: define rebuild trigger
- **low** `high-stale-docs` in `line:1`: stale docs noted
  - recommendation: measure and reduce stale documents
```

A record that passes every check looks like this:

```text
last_refresh 2026 rebuild_trigger docs_changed stale_docs low
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/rag_refresh_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
