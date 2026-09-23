# Install

This repository contains the shareable portion of `~/.config/goose`:
`config.yaml`, `permission.yaml`, active recipes, the DashScope custom-provider
definition, and the operational README.
The repository also tracks the automatic token-retrospective recipe and the
context/token-efficiency implementation note.

It intentionally excludes authentication tokens, session history, installed app
data, environment files, and local backup copies. Set required credentials (for
example `DASHSCOPE_API_KEY`) in your shell or secrets manager; never add them to
this repository.

To install into a fresh Goose setup, clone this repository and copy its tracked
files into `~/.config/goose`. Preserve any existing authentication material in
`~/.config/goose/chatgpt_codex/`.

The orchestrator **is** part of this repository since 2026-09-22, because
`ENS-WORKFLOW-001` (the delivery workflow of `agabuza/ensans-storefront`)
names its commands step by step:

```bash
install -Dm755 bin/gsp            ~/.local/bin/gsp
install -Dm755 libexec/gsp-review-io ~/.local/libexec/gsp-review-io
install -Dm755 libexec/gsp-spec-index ~/.local/libexec/gsp-spec-index   # needs python3 >= 3.9
```

`gsp-spec-index` is the deterministic spec index (2026-09-23): `gsp index`,
`gsp spec get`, `gsp decision status` and the resolved `reading` a review round
is handed all go through it. Run `tests/run` after installing to prove the
three binaries agree.

`gsp` reads `META_API_KEY` from the environment or `~/.config/goose/muse-api-key`
(never committed) and `DASHSCOPE_API_KEY` from the environment. `gsl` remains a
local convenience outside this export.
