## 環境の層（個人の環境）

この節は、claude-harness-home（個人の環境の層）が共通の CLAUDE.md の後ろにつなげたもの。直すときは
claude-harness-home の `claude/CLAUDE.md` で直す。

### 計算

共通の CLAUDE.md の「ツール」の節と、/delegate、/handoff が「環境の層の CLAUDE.md の「計算」の項」と指すのは、この項。

- 計算のスキルは /slurm-run。重い計算は r995 の Slurm の待ち行列に `~/.claude/scripts/slurm-run.sh` で投げる（r995 以外の
  ホストでは `/mnt/r995/github` の下で投げる）。投げる前に /slurm-run を読み、投げ方と待ち方はそこに従う
- 区分は `timed`、`record`、`decision`、`trial`（意味は /slurm-run）
- 投げるコマンドの形: `cd <worktree> && ~/.claude/scripts/slurm-run.sh --class <区分> --ref '<参照>' --purpose '<目的>' -t <見積もり> <名前> '<コマンド>'`
- 投げ済みのジョブを番号から待つコマンド: `cd <worktree> && ~/.claude/scripts/slurm-wait.sh <番号>...`（すべてが終わってから
  1 度だけ通知が来る）
- 待ち行列を見るコマンド: `~/.claude/scripts/slurm-queue.sh`
- 出力の行: ジョブの番号は `JOB:`、ログは `LOG:`、成否は `EXIT:`（行のジョブの順）、時間は `TIME:`、投げられなかった理由は
  `ERROR:`（意味は /slurm-run と `claude/scripts/slurm-run.sh` の先頭）
