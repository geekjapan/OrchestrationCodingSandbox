# OrchestrationCodingSandbox

オーケストレーション関連コードの実験用サンドボックスリポジトリ。

## リポジトリの状態

- ソースコード、ビルドツール、テストランナー、パッケージマネージャーは未設定。
- `.claude/worktrees/` はローカルワークフローデータ。ソースとして扱わない。

## 利用可能な CLI コーディングエージェント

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

## ブランチ

- `feature/<kebab-name>` 形式のフィーチャーブランチを作成する。
- `main` に直接コミットしない。

## 検証

- ツール導入前: ビルド・テスト・リンタは実行不可なので試みない。
- ドキュメントのみの変更時: `git diff --check` で差分を確認する。
- ツール導入時: 実行可能なコマンドをこのファイルに追記してから次に進む。
