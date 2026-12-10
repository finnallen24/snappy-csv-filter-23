# snappy-csv-filter

> Lightweight Python CLI utility (da007a) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/finnallen24/snappy-csv-filter.git
cd snappy-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "echo, foxtrot, prism"
csv-filter --verbose
```

## Highlights

- Build `0.8.7` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 finnallen24.
