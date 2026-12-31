# ellendominguezwrc-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m ellendominguezwrc_kit.cli --help
```

```python
from ellendominguezwrc_kit.core import EllendominguezwrcTool

tool = EllendominguezwrcTool()
print(tool)
```

## Layout

```
ellendominguezwrc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 ellendominguezwrc
