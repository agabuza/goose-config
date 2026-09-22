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
```

`gsp` reads `META_API_KEY` from the environment or `~/.config/goose/muse-api-key`
(never committed) and `DASHSCOPE_API_KEY` from the environment. `gsl` remains a
local convenience outside this export.
