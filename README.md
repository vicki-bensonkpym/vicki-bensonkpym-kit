# vicki-bensonkpym-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m vicki_bensonkpym_kit.cli --help
```

```python
from vicki_bensonkpym_kit.core import VickiBensonkpymTool

tool = VickiBensonkpymTool()
print(tool)
```

## Layout

```
vicki_bensonkpym_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 vicki-bensonkpym
