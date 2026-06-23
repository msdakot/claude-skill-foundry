---
name: hermes-tweet
description: Native Hermes Agent X/Twitter plugin with read-first workflows and explicit action-gated posting.
source: https://github.com/Xquik-dev/hermes-tweet
license: MIT
---

# Hermes Tweet

Hermes Tweet adds X/Twitter search, account reads, trend checks, monitoring,
webhooks, media workflows, and explicit action-gated posting to Hermes Agent.
It is published as the `hermes-tweet` Python package and keeps read tools
separate from write-like account actions.

## Install

Recommended Hermes install:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Python package install:

```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermes-tweet
hermes plugins enable hermes-tweet
```

## Configure

Set `XQUIK_API_KEY` in the Hermes runtime environment or in `~/.hermes/.env`.
Action endpoints stay disabled unless `HERMES_TWEET_ENABLE_ACTIONS=true`.

## Resources

- Repository: <https://github.com/Xquik-dev/hermes-tweet>
- PyPI: <https://pypi.org/project/hermes-tweet/>
- Manifest: [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json)
