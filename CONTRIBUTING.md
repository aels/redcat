# Contributing

RedCat uses Python 3.9+ and only the Python standard library.

## Before you change code

1. Keep changes focused.
2. Do not add Python dependencies unless the PR explains why stdlib cannot solve the problem.
3. Do not commit runtime engagement data, including `case/`, `__pycache__/`, secrets, tokens, target-specific artifacts, or exploit traffic.
4. Do not add third-party library content without a compatible public license and provenance.

## Required checks

Run all checks from the repository root:

```sh
python3 skills/redcat/scripts/smoke.py .
python3 skills/redcat/scripts/verify_index.py .
python3 skills/redcat/scripts/golden_rank.py .
```

All commands must print `PASS`.

## Library index changes

After editing `library/INDEX.tsv`, regenerate ranker statistics:

```sh
python3 skills/redcat/scripts/build_rank.py --index library/INDEX.tsv --out library/INDEX.rank.json
```

Then rerun `verify_index.py`. It fails when `library/INDEX.rank.json` is stale.


## Style

- Python: compatible with Python 3.9+, stdlib-only.
- Shell commands in documentation should use `python3` unless the context requires `python`.
- Keep router, index, manifest, and documentation counts consistent.
- Keep skill and router wording direct and testable.

## Security content

RedCat is for explicitly authorized security testing only.
Contributions must not include unauthorized target data, real secrets, or instructions targeting a specific third party without authorization.
