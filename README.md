# ziwud

ziwud exists because worktree list on Git repositories kept going wrong in our scripts.

Worktree list checks for Git repositories (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m ziwud sample.git
```

From code:

```python
from main import run

code = run(["--stop", "sample.git"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: branch names can contain slashes, which look like paths; and separately, merged branches are not always deleted on the remote.

## Setup

```sh
pip install git+https://github.com/gomyx/ziwud
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Commit dates and author dates differ after a rebase.
- Shallow clones hide history that age checks depend on.
- Tags can be lightweight or annotated, with different metadata.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N refs |

## Not supported

No automatic repair of broken refs; they are listed instead.

## Common questions

**Does it touch the original Git repositories?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads refs incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Default branch names vary between main, master and others.

## Example run

```
[FIXABLE] ziwud ref=1 branch names can contain slashes, which look like paths
[FIXABLE] ziwud ref=2 merged branches are not always deleted on the remote
[OK] ziwud ref=3 commit dates and author dates differ after a rebase
[OK] ziwud ref=4 shallow clones hide history that age checks depend on
[WARN] ziwud ref=5 tags can be lightweight or annotated, with different metadat
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- No release yet.
