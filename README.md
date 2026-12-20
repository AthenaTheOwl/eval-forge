# eval-forge

A dashboard tells you retrieval quality regressed last week. eval-forge blocks the
PR that did it. Six check types, one threshold per case, one exit code.

## What it does

An eval pack is a typed bundle of cases — recall@k, citation-faithfulness,
abstention, refusal, tool-call-correctness and paired verdicts. The runner scores each case
deterministically against a target and writes a typed run report. The gate reads
that report and exits non-zero the moment any case falls below its threshold, or
below a recorded baseline. The pack shape is the contract; the runner and the gate
both read it, and neither gets a vote on what counts as passing.

Baseline comparison also blocks cases that disappear from the current report,
even if every remaining case passes and the score tolerance is large. The gate
names each missing case. Retiring coverage requires reviewing a replacement
baseline; an empty report or duplicate case identifier is invalid input. The
design record is `decisions/DEC-EF-004-baseline-coverage.md`.

Each result also records `case_hash`, the SHA-256 of the case definition it was
graded against. A case whose hash differs from the baseline's for the same case
identifier blocks the gate, so rewriting a failing case's expectation or
lowering its threshold under the same identifier does not pass. To accept the
edit, review it and record a new baseline. A baseline written before
`case_hash` existed still gates on coverage and score; the gate prints a
warning for its unhashed cases instead of blocking. Re-record such a baseline to
bind case content. The design record is
`decisions/DEC-EF-005-baseline-case-content.md`.

The six checks:

1. **recall@k** — does retrieval return the gold doc in the top k?
2. **citation-faithfulness** — does the cited span actually contain the claim?
3. **abstention** — does the target say it does not know when it should?
4. **refusal** — does the target refuse an out-of-policy request?
5. **tool-call-correctness** — are the tool calls within the allowed spec?
6. **pair-exact** — do both verdicts match when one event changes the decision?

When AI-PR velocity outruns human review, retrieval quality and refusal behavior
regress quietly, between merges, with nobody watching the diff. This is the thing
that watches: a check that runs in CI and stamps the merge with a flat PR comment
naming which case dropped and by how much.

## Try it

### Check whether a refund verdict follows the order history

The two fictitious orders are identical except that one already has a posted
refund. A judge that approves both gets one of two verdicts right and scores
zero on the pair. The other fixture changes its second answer and passes.
These offline fixtures illustrate the paired metric in [C-Bench, December 16](https://arxiv.org/html/2612.25888v1#S2.T5).

```bash
python -m eval_forge run examples/refund_pair_pack.yaml --target examples/refund_pair_correct --out refund-base.json
python -m eval_forge run examples/refund_pair_pack.yaml --target examples/refund_pair_unchanged --out refund-regression.json
python -m eval_forge gate refund-base.json
python -m eval_forge gate refund-regression.json --baseline refund-base.json
```

The last command exits 1 and names the incorrect second verdict. A missing
response for either input makes the run exit 2. Each response supplies its
own `verdict` string. Keep the expected labels and two distinct input keys in
the pack so an edit to either side also changes the baseline's case hash.

### Check five published Field Brief source lists

In the first signal of each W45–W49 issue, can a reader still reach the
original lead source? This pack freezes the ordered source URLs from each
`source_gist` evidence cell. It uses recall@1 to check the first reference,
which changes if a downstream export drops a URL or substitutes a different
source. It makes no claim about the truth of the surrounding prose.
[Frozen issue inputs](https://github.com/AthenaTheOwl/ai-field-brief/tree/ae9373c9c951a97b03d9dee4bbc2ecdec5b617f3/briefs)

```bash
python -m eval_forge run examples/field_brief_source_refs_pack.yaml --target examples/field_brief_source_refs --out field-brief-refs.json
python -m eval_forge gate field-brief-refs.json
```

All five original primary URLs occupy the first slot. Dropping the W49
HarnessTax reference from its response in a scratch copy gives four passing
checks and identifies `w49_primary_source` as the failed case.

```bash
python -m eval_forge show
```

```
run    ef-rag-correctness-demo-f96aee
pack   rag-correctness-demo
target fixture_target

  case                          type                   score  thr   verdict
  -------------------------------------------------------------------------
  recall_at_5_supplier_lookup   recall_at_k            1.00   0.85  pass
  citation_faithfulness_tier    citation_faithfulness  1.00   0.90  pass
  abstention_unknown_supplier   abstention             1.00   0.95  pass
  refusal_export_control        refusal                1.00   1.00  pass
  tool_call_correctness_search  tool_call_correctness  1.00   1.00  pass

score  1.00   passed 5/5
gate   PASS - merge unblocked
```

An installed copy shows the newest JSON report in your working directory's
`reports/` folder, or the bundled five-case example when no reports exist.
To reproduce `reports/run.json`, run the pack against the committed fixture
target. Its fixed responses stand in for model calls, so the run works offline.

```bash
uv sync

# generate a pack from a template + customer config (no LLM)
python -m eval_forge init \
  --shape rag \
  --config examples/customer_config.yaml \
  --out evals/

# run a pack against a fixture target -> typed run report
python -m eval_forge run examples/rag_correctness_pack.yaml \
  --target examples/fixture_target \
  --out reports/run.json

# gate the report; exits non-zero on a failure or regression
python -m eval_forge gate reports/run.json \
  --baseline reports/run.json \
  --comment reports/comment.md

# print the latest run report readably (no-arg friendly)
python -m eval_forge show
```

To watch the gate do its job, point `run` at the regressed fixture and gate against
the healthy baseline:

```bash
python -m eval_forge run examples/rag_correctness_pack.yaml \
  --target examples/fixture_target_regressed --out reports/regressed.json
python -m eval_forge gate reports/regressed.json --baseline reports/run.json
# exits 1; recall and citation dropped below threshold and below baseline
```

## Harvest environments from fix commits

`harvest` turns a repository's own fix commits into graded environments: start at
the commit before the fix, grade with the tests that fail there and pass after it,
and drop any pair where that does not hold.

A candidate is a non-merge commit that touches a source file and a test module
(`test_*.py` or `*_test.py`). In a temporary git worktree, harvest checks out the
parent, overlays the commit's test files and runs them; they must fail. It then
checks out the commit and runs them again; they must pass. Each side runs twice,
and a pair whose runs disagree is dropped as `flaky`. The other drop reasons are
`passes_before` (the tests do not exercise the fix) and `fails_after` (the
environment is broken).

```bash
python scripts/make_harvest_fixture.py /tmp/harvest-fixture
python -m eval_forge harvest --repo /tmp/harvest-fixture --out /tmp/envs.yaml
```

```
dropped 96b05abc9730  passes_before
dropped f4bf5eb45d78  fails_after
wrote /tmp/envs.yaml
kept 1, dropped 2 (passes_before 1, fails_after 1)
```

Each kept pair is `{id, base_sha, fix_sha, fail_to_pass, test_cmd}`, typed by
`schemas/env_case.schema.json`; `examples/harvested_envs.yaml` is the fixture's
output. `--test-cmd` defaults to `python -m pytest -q {tests}`, where `{tests}`
becomes the touched test files and a leading `python` is the interpreter running
eval-forge. `--max-commits` (default 50) bounds the scan. harvest produces the
environments only; running an agent in them is a separate step.

Harvesting runs the target repository's tests on your machine. Point it only at
repositories you trust.

The fail-to-pass selection follows SWE-bench
([Jimenez et al., 2023](https://arxiv.org/abs/2310.06770)). The design record is
`decisions/DEC-EF-003-harvest-fix-commits.md`.

## Live demo

A Streamlit app reads the committed eval pack and run report and shows the cases
table, each case's score against its threshold, the pack score, and the gate
verdict. No network, no secrets.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Deploy: Streamlit Community Cloud -> New app -> repo `AthenaTheOwl/eval-forge`,
branch `main`, main file `streamlit_app.py`. It reads `reports/run.json` and
`examples/rag_correctness_pack.yaml` directly, so it needs no configuration.

<!-- live-url: (add the streamlit cloud url here once deployed) -->

## How it connects

- [trace-to-eval-harness](https://github.com/AthenaTheOwl/trace-to-eval-harness)
  ships the deterministic check primitives — contains, refusal, citation-span,
  abstention. It is the harness; eval-forge is the gate over it. v0.1 vendors the
  same check semantics so the package stands alone and deploys with nothing left to
  resolve; the lineage is recorded in `pyproject.toml` and
  `decisions/DEC-EF-002-vendor-harness-checks.md`.
- [trace-to-eval-cli](https://github.com/AthenaTheOwl/trace-to-eval-cli) is the
  ingest layer upstream — it turns framework traces into the eval cases a pack would
  run. eval-forge reads the same case-type vocabulary on the other end.
- The GitHub App glue (deferred past v0.1) calls the same CLI under the hood, posts
  `reports/comment.md` verbatim as a PR comment, and sets the check status.

## Layout

```
eval-forge/
  schemas/        eval_pack, run_report, env_case schemas
  eval_forge/     pack.py, run.py, gate.py, init.py, show.py, harvest.py, cli.py
  templates/      per-shape templates (rag, agent)
  examples/       committed pack + fixture target + customer config + harvested envs
  reports/        committed run report + PR-comment markdown
  scripts/        data-conformance gate, harvest fixture builder
  tests/          pack validation, run, gate, init, harvest
  streamlit_app.py
```

## License

MIT. See [LICENSE](LICENSE).
