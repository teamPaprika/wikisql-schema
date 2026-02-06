# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WikiSQL is an archived Salesforce Research benchmark for text-to-SQL: mapping natural language questions to SQL queries over Wikipedia tables. Accompanies the paper "Seq2SQL: Generating Structured Queries from Natural Language using Reinforcement Learning".

## Common Commands

```bash
# Install dependencies (use uv or pip)
uv venv && uv pip install -r requirements.txt
tar xvjf data.tar.bz2

# Validate dataset integrity
python test/check.py

# Evaluate predictions against ground truth
python evaluate.py data/dev.jsonl data/dev.db <pred_file>
# Output: {"ex_accuracy": ..., "lf_accuracy": ...}

# Annotate with CoreNLP (requires server at localhost:9000)
# Start server: docker run -p 9000:9000 vzhong/corenlp-server
python annotate.py --din data --dout annotated

# Docker integration test
docker build -t wikisqltest -f test/Dockerfile .
docker run --rm --name wikisqltest wikisqltest
```

## Architecture

### Query Representation (lib/query.py)

Queries use a restricted SQL schema:
- `sel`: column index to SELECT (single column only)
- `agg`: aggregation index (0=none, 1=MAX, 2=MIN, 3=COUNT, 4=SUM, 5=AVG)
- `conds`: list of `[column_index, operator_index, value]` (operators: 0='=', 1='>', 2='<')

The `Query` class supports parsing from dict, token sequence (seq2seq), partial sequence (WHERE-only), and tokenized dict formats.

### Database Engine (lib/dbengine.py)

`DBEngine` executes Query objects against SQLite. Key details:
- DB columns are named `col0, col1, ...` (not original headers)
- DB table names: `table_{phase}_{id_with_underscores}` (e.g., `table_1_1000181_1`)
- String values are stored **lowercase** in the DB
- Uses `babel` for robust decimal parsing of condition values

### Evaluation (evaluate.py)

Two metrics:
- **Execution accuracy (ex_accuracy)**: predicted query returns same results as gold query
- **Logical form accuracy (lf_accuracy)**: predicted query structure exactly matches gold

Prediction file format: JSONL with `{"query": {"sel": ..., "agg": ..., "conds": [...]}}` per line.

### Annotation Pipeline (annotate.py)

Tokenizes questions/headers/values via CoreNLP and produces seq2seq training data with special symbols (SELECT, WHERE, AND, COL, TABLE, etc.). Output includes `seq_input`, `seq_output`, and `where_output` fields.

## Data Format

- `data/*.jsonl` — questions with SQL query structure
- `data/*.tables.jsonl` — table schemas with headers, types, rows
- `data/*.db` — SQLite databases for query execution
- Splits: train (56K questions, 18K tables), dev (8K, 2.7K), test (16K, 5.2K)
