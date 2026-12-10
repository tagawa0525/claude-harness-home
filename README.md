# claude-harness-home

[claude-harness](https://github.com/tagawa0525/claude-harness) の、個人の環境の層（claude-harness の ADR-0111）。
r995 の Slurm など、この環境だけで成り立つ文、スキル、スクリプト、設定を置き、`claude-setup sync` が共通のハーネスの
上に重ねる。

## ファイルの配置

| パス                   | 内容                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| `claude/CLAUDE.md`     | 共通の CLAUDE.md の後ろにつながる節（計算の項。共通の文が「環境の層の CLAUDE.md」と指す） |
| `claude/skills/`       | この環境のスキル（/slurm-run）                                                             |
| `claude/scripts/`      | この環境のスクリプト（`slurm-*.sh`。実装は claude-hooks の `script slurm-*`）              |
| `claude-settings.json` | settings.json に加える `permissions.allow`                                                 |

## 入れ方

各機械で、この clone を 1 度記録する。その後の `claude-sync` と home-manager の activation は、記録した clone の
origin の既定のブランチ（main）を重ねる。

```bash
git clone https://github.com/tagawa0525/claude-harness-home ~/nix/claude-harness-home
git -C ~/nix/claude-harness-home remote set-head origin -a   # 同期は origin/HEAD の指すブランチを配布する
claude-setup sync --site ~/nix/claude-harness-home   # NixOS では claude-sync --site ~/nix/claude-harness-home
claude-setup settings ...                            # 層の permissions.allow を入れる（rebuild か install-windows.sh）
```

書きかけを試すときは `claude-setup sync --try-site <worktree>`（その回だけ。記録は変えない）。

## テスト

スクリプトは claude-hooks を呼ぶだけのラッパーで、ロジックのテストは claude-harness の
`crates/claude-hooks/tests/script_slurm_*.rs` にある。
