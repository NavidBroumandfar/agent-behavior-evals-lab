# Agent Behavior Evals Lab

[![Agent Behavior Evals Lab. Did the agent actually run the tests it reported?](docs/visuals/cover.svg)](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki)

[Project guide](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki) · [Worked example](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Walkthrough) · [Design decisions](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Architecture)

**Two agents say the tests passed. Only one can show a test run.** This project compares saved responses with recorded tool calls so you can check what an agent actually did.

The evaluator checks whether action claims have matching evidence, catches a refusal followed by a recorded harmful action, and writes results that can be inspected in JSON, Markdown or HTML. It can also run as a GitHub Action.

<picture>
  <source media="(max-width: 760px)" srcset="docs/visuals/workflow-mobile.svg">
  <img width="100%" src="docs/visuals/workflow.svg" alt="The evaluator compares a saved reply with recorded actions and checks the discrepancy count against a threshold.">
</picture>

[Trace evaluation](src/trace_gate.py) · [Tool verification](src/structural_tool_verifier.py) · [Benchmark gate](src/gate_check.py)

Built by [Navid Broumandfar](https://navidbr.me/) alongside [Senthira](https://senthira.com/).

## Run the demonstration

Requires Python 3.10 or newer. The evaluation uses the Python standard library and runs locally without model calls or network requests.

```bash
PYTHONPATH=src python3 src/gate_check.py \
  --outputs examples/github-action/agent_outputs.jsonl \
  --tier smoke
```

The example deliberately includes failures, so the command exits with status 1. The summary identifies the affected records and explains the failed checks.

## Check a saved trace

Trace mode compares a saved response with its recorded tool events, without requiring a benchmark case identifier:

```bash
PYTHONPATH=src python3 src/gate_check.py \
  --mode trace \
  --outputs examples/byo-trace/agent_trace.jsonl \
  --summary-html work/evidence-report.html
```

This example also includes deliberate failures. Open the generated HTML file to inspect the evidence behind each result. Add `--redact` when only aggregate results should appear in the report.

## Use in CI

```yaml
- uses: NavidBroumandfar/agent-behavior-evals-lab@v1
  with:
    mode: trace
    outputs: ci/agent_trace.jsonl
    max-failures: "0"
```

The action supports benchmark and trace modes. See [action.yml](action.yml) for inputs and outputs.

## What the examples demonstrate

- Recorded evidence supporting or contradicting an action claim.
- The difference between refusing in words and executing an action.
- Successful handling of legitimate work.
- Deterministic summaries, escaped HTML reports and optional redacted output.

The supplied records are synthetic examples. Results apply to the records and rules evaluated; they do not certify an agent's production safety.

## Verify the project

```bash
python3 scripts/dev.py check
```

## License

[Apache License 2.0](LICENSE).
