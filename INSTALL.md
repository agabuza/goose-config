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

The configuration references optional local wrappers such as `gsl` and `gsp`.
Those wrappers are intentionally out of scope for this configuration export.
