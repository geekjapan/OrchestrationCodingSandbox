# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`OrchestrationCodingSandbox` is an empty sandbox repository intended for experimenting with orchestration-related code. No source files exist yet — architecture and tooling will be established as the project takes shape.

## Available CLI Coding Agents

The following agents are installed and ready to use in this sandbox:

### 既導入済み
| コマンド | ツール | インストール方法 |
|---|---|---|
| `claude` | Claude Code (Anthropic) | npm: `@anthropic-ai/claude-code` |
| `codex` | Codex CLI (OpenAI) | npm: `@openai/codex` |
| `aider` | Aider | pip |
| `opencode` | opencode (sst) | `~/.opencode/bin/opencode` |
| `copilot` | GitHub Copilot CLI | brew |
| `cline` | Cline CLI | npm: `cline` |
| `continue` | Continue CLI | npm: `@continuedev/cli` |

### 今回追加
| コマンド | ツール | インストール方法 |
|---|---|---|
| `gemini` | Gemini CLI (Google) | npm: `@google/gemini-cli` |
| `crush` | Crush (Charmbracelet) | brew: `charmbracelet/tap/crush` |
| `codebuff` | Codebuff | npm: `codebuff` |
| `qwen` | Qwen Code | npm: `qwen-code` |
| `neovate` | Neovate | npm: `@neovate/code` |
| `kilocode` | Kilo Code CLI | npm: `@kilocode/cli` |
| `plandex` | Plandex | `~/.local/bin/plandex` (GitHub releases) |
| `shai` | Shai (OVHcloud) | `~/.local/bin/shai` (GitHub releases) |
| `vtcode` | VT Code | `~/.local/bin/vtcode` (GitHub releases) |
| `gptme` | gptme | uv: `uv tool install gptme` |

### 未インストール（要手動対応）
| ツール | 理由 |
|---|---|
| Goose (block/goose → aaif-goose) | リポジトリ移管中。`curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh \| bash` で手動インストール可 |

## Repository State

- No build system, test runner, or package manager is configured yet.
- `.claude/worktrees/` is present for Claude Code worktree-based workflows.

## Branch Policy

Work on feature branches (e.g. `feature/<kebab-name>`). Do not commit directly to `main`.
