# Contributing

Thanks for looking. This repo has one rule above the others: **a claim ships with the thing
that makes it a claim.** A number needs its interval, a guarantee needs the simulation that
counts how often it breaks, and a decision needs an ADR. Most review comments come back to
that.

## The most valuable contribution needs no code

The claim-level factuality certificate ([ADR 0017](docs/adr/0017-claim-level-conformal-factuality.md))
has everything except its calibration set: a few hundred answer sentences, each labelled for
whether its passages support it. That is human work, and the [labeling guide](docs/LABELING-GUIDE.md)
([한국어](docs/LABELING-GUIDE.ko.md)) walks through it. A labelled batch is worth more than
most code PRs, because without one the threshold cannot be certified at all.

## Running the checks

Each layer runs on its own, and none of the first three needs the stack:

```bash
make eval-test                       # 292 harness tests, standard library only (~2 min)
make eval-stats                      # what the gold set can resolve, from the labels alone
cd backend && ./gradlew test         # 142 tests. The Testcontainers ITs need Docker
python3 scripts/check_images.py      # every pulled image still exists upstream

make up && make seed-corpus && make eval-gate    # the full retrieval gate, as CI runs it
```

CI runs all of these. `eval` boots the real stack and is gated on retrieval quality, so
change a retrieval constant and you will see what it did to the intervals.

## Pull requests

- **Commits** follow the existing history: `type(scope): what changed, and why it matters`,
  then a body that explains the reasoning. Read `git log` for the tone.
- **Changing a decision**: add an ADR in `docs/adr/` instead of editing the old one. Several
  ADRs here overturn earlier ones, and that record is the point.
- **New statistics**: test against a closed form or an independent implementation, and add a
  simulation that measures the guarantee, with a negative control where one exists. See
  `eval/test_*.py` for the pattern.
- **The vendored action** (`.github/actions/rag-eval-gate/`) must stay byte-identical to
  `eval/`. CI's `action-sync` job enforces this.
- **Container images** used by tests live in `backend/.../TestImages.java`, so the image
  check can see them.

## Reporting a problem

Open an issue with the template that fits. For a number you think is wrong, the most useful
report says which command produced it and what you expected. That is the same standard the
README holds itself to.
