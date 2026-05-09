# tap-http-retry-kit

README.md for a minimal reference repo layout (companion to the blog series).

## Usage

**How to use**: clone, install from **pyproject.toml**, run **pytest**. **Getting started** locally:

```python
# tests/test_smoke.py — import check
def test_pkg_import():
    import example_stub  # noqa: F401
```

## Layout

- **README.md** (this file)
- **pyproject.toml** — project metadata
- **tests/test_smoke.py** — **pytest** entry
- `.github/workflows/ci.yml` — CI **workflow**

We reference **unittest** compatibility where teams still mix runners.

```mermaid
flowchart LR
  PR --> ci.yml
  ci.yml --> pytest
```

## Notes

Starter repo naming for retry helpers; keep policies next to call sites.

Optional **requirements.txt** works alongside **pyproject.toml**; the GitHub Actions **workflow** still runs **pytest** on each push.
