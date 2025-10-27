# pwtool

**pwtool — Password Strength Analyzer & Custom Wordlist Generator**

Educational tool for analyzing password strength and generating targeted wordlists from user-provided hints.
Safe and intended for defensive / educational use only.

## Features
- Estimate password entropy and provide human-readable scoring + recommendations.
- Generate custom targeted wordlists from hints (names, pets, places) with leetspeak, year variants, and suffixes.
- CLI and importable package.
- Optional integration with `zxcvbn` for improved scoring (install extra: `pip install pwtool[zxcvbn]`).

## Quick start

```bash
# from the repo root
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Analyze a password
pwtool analyze "P@ssw0rd2023!"

# Generate a custom wordlist
pwtool gen --hint alice --hint fluffy --extra liverpool --start-year 2015 --end-year 2023 --max 1000 --out alice_wordlist.txt
```

## Project layout
- `pwtool/` — package source
- `tests/` — pytest unit tests
- `examples/` — sample outputs
- `.github/workflows/` — CI (pytest + lint)
- `Dockerfile` — containerized usage
- `pyproject.toml` — build metadata

## Contributing
See `CONTRIBUTING.md`.

## License
MIT — see `LICENSE`.
