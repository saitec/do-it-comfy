# Changing something

## Common jobs

| I want to | Go to |
|---|---|
| Fix words on the site | `docs/index.html`. The pencil on GitHub is fine |
| Fix the README | [README.md](README.md) |
| Fix a tool or the server | `comfyui_harness/` |
| Improve a playbook | `skills/<name>/SKILL.md` |
| Fix a recipe or a preset | Send it to [Fuobe](https://github.com/workingprototype/Fuobe). Ours are copied from there |
| Change an animated page | `site/`, then build it. See [site/README.md](site/README.md) |

## Check it

```bash
pip install aiohttp
```

```bash
python -m unittest discover -s tests -t .
```

It takes about ten seconds and needs no GPU. If you can, also try it in a real ComfyUI and say which GPU you used.

To see the site:

```bash
python3 -m http.server 8000 --directory docs
```

## Going live

A push to `main` that changes `docs/` updates the site. The tests run separately and **don't hold the site back**, so wait for green before you merge.

## If a bad version goes live

`git revert <commit>` and push. The old version comes back the same way the bad one arrived.

## You see this, do that

| You see | Do |
|---|---|
| `No module named aiohttp` | Install it, above |
| A parity test fails | You changed the sizing. Change it back |
| The site didn't move | You changed something outside `docs/` |

Found a way past the token? Tell Sai privately, not in an issue.
