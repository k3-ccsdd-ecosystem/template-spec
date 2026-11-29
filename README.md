# template-spec

CCSDD エコシステム（Claude Code を前提にしたスペック駆動開発）の spec リポジトリの雛形。GitHub のテンプレートとして製品の spec リポジトリ（例: `todo-spec`）を作り、段階 1（企画）と段階 2（UX 設計）を `claude -p` で進める。[core](https://github.com/k3-ccsdd-ecosystem/core) の配布物（`.ccsdd/`、`.claude/`、`core.lock`）、成果物ディレクトリ、CI、ruleset の定義を持つ。

製品リポジトリでは、この README と `docs/decisions-local.md` を製品の内容に書き換えるか消してよい。

この README の構成:

1. 製品リポジトリの作り方
2. ディレクトリとファイル
3. CI と ruleset
4. core への追従
5. ライセンス

段階の進め方と判定は `.ccsdd/docs/` にある（段階ごとの小項目は [`stages/`](./.ccsdd/docs/stages/)、判定の流れと完了条件は [`gates.md`](./.ccsdd/docs/gates.md)、ID は [`ids.md`](./.ccsdd/docs/ids.md)）。雛形で置いた暫定の決定は [docs/decisions-local.md](./docs/decisions-local.md)（T 系）。

## 1. 製品リポジトリの作り方

段階 1 の小項目 1-1 に当たり、人が行う。前提は git、gh（組織の管理者で認証済み）、Node.js 24 以上、Claude Code。core を配り直すときは core のクローンも使う（4 節）。

1. GitHub のテンプレートからリポジトリを作る。コマンドは [`.ccsdd/docs/stages/stage-01.md`](./.ccsdd/docs/stages/stage-01.md#2-作業の進め方) の 2 節。組織が Free プランなら、ruleset を使うために公開リポジトリにする（D12）
2. ruleset とマージ後のブランチの自動削除を適用する。テンプレートからの作成でコピーされるのはファイル（選んだときはブランチも）で、ruleset とリポジトリの設定（`delete_branch_on_merge`）は引き継がれない。作ったリポジトリのルートで実行する:

   ```bash
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/main.json
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/stage.json
   gh api repos/<組織>/<製品>-spec/rulesets --jq '.[].name'   # main と stage が出る
   gh api -X PATCH repos/<組織>/<製品>-spec -F delete_branch_on_merge=true --jq .delete_branch_on_merge   # true が出る
   ```

3. 1-1 の仕上げに使う作業ブランチ `init/<製品>-spec` を、リモートの main から作る（T13）:

   ```bash
   git fetch origin main
   git switch --no-track -c init/<製品>-spec origin/main
   ```

4. 雛形から複製された LICENSE を消し（`git rm LICENSE`）、README.md と docs/decisions-local.md を製品の内容に書き換えるか消す
5. 雛形の core が最新かを確かめる。2 つのコミットが違えば core が雛形より新しいので、4 節の 2・3 の手順で core の main を配り直す（T14）:

   ```bash
   grep '"commit"' core.lock
   git ls-remote https://github.com/k3-ccsdd-ecosystem/core refs/heads/main
   ```

6. 作った直後の状態を確かめる。gate-check は、段階 1 の成果物が無いため不合格（終了コード 1）になるのが正しい。段階 1 の成果物がそろうと合格する:

   ```bash
   node .ccsdd/gate-checker/dist/gate-check.mjs --stage 1 --root . --no-write
   CCSDD_DRY_RUN=1 bash .ccsdd/scripts/run-stage.sh 1 1-2   # 起動するコマンドを表示する
   ```

7. 変更をコミットして push し、PR を作る。CI（`core-lock`、`gate-check`）の合格を確かめてマージする
8. ローカルの main に切り替えて最新にする（`git switch main` → `git pull --ff-only origin main`）
9. 段階 1 を起動する: `bash .ccsdd/scripts/run-stage.sh 1 <小項目 ID>`。小項目の順序と引数は [`.ccsdd/docs/stages/stage-01.md`](./.ccsdd/docs/stages/stage-01.md#2-作業の進め方) の 2 節、起動の仕組みは [core の README の「段階の実行」](https://github.com/k3-ccsdd-ecosystem/core#段階の実行)

- 3: `stage-<n>` は使わない。`stage-<n>` からの PR は判定の PR として、CI の `gate-check` が判定記録まで検査し、不合格になる（3 節）
- 4: 製品リポジトリは LICENSE を置かない（全権利保留。D26）。README.md と docs/decisions-local.md は雛形の説明
- 6: `--no-write` を外すと `gates/gate-1.result.json` が書かれる。この結果はコミットしない
- 7: PR のタイトルは、ID の無い PR の形（`<type>: <要約>`。[`.claude/rules/git-issue-pr.md`](./.claude/rules/git-issue-pr.md)）
- 8: `run-stage.sh` は作業ツリーの `.claude/` の設定と skill で起動する。マージした後のローカルは、3 の作業ブランチのまま残っている

## 2. ディレクトリとファイル

配置の意味は [core の README の「構成」](https://github.com/k3-ccsdd-ecosystem/core#構成)にある「製品リポジトリ（spec）の配置」と同じ。この表は変更のしかたを示す。

| パス | 中身 | 変更のしかた |
|---|---|---|
| `docs/01-planning/` | 段階 1 の成果物 | skill が作る |
| `docs/02-ux/`（`stories/` を含む） | 段階 2 の成果物 | skill が作る |
| `gates/` | 判定記録と機械チェックの結果 | skill と判定者 |
| `.ccsdd/` | core の配布物と実行記録（`runs/`） | 手で変えない |
| `.claude/` | AI 設定 | 手で変えない |
| `core.lock` | 配布元の core のコミットとファイルの hash | 手で変えない |
| `.github/workflows/ci.yml` | CI | 雛形に合わせる |
| `.github/rulesets/` | ruleset の定義 | 雛形に合わせる |
| `docs/decisions-local.md` | 雛形の暫定決定 | 消してよい |
| `LICENSE` | 雛形のライセンス（MIT） | 製品リポジトリでは消す |

- `.ccsdd/`、`.claude/`、`core.lock` は core から配る。CI が手の変更を検出する（3 節）。直したい点は core へ Issue か PR を出す（D5）
- `.ccsdd/runs/` は `run-stage.sh` の結果 JSON と判定の PR 本文の置き場で、コミットしない（`.gitignore` に入れてある）
- 各ディレクトリの `.gitkeep` は、空のディレクトリを git に残すための空ファイル

## 3. CI と ruleset

| 名前 | 種類 | 内容 |
|---|---|---|
| `core-lock` | CI の job | 配布物と `core.lock` の一致 |
| `gate-check` | CI の job | 成果物と判定記録の検査 |
| `main` | ruleset | 削除・force push の禁止、PR 必須、必須チェック |
| `stage` | ruleset | `stage-*` の force push の禁止 |

- `core-lock`: `core.lock` の `commit` の core を取得し、その `scripts/sync-core.sh --check` で、`.ccsdd/` と `.claude/` の配布物（`runs/` を除く）を `core.lock` と照合する（hash、実行権限、ファイルの過不足。T12）
- `gate-check`: 判定記録 `gates/gate-<n>.md` がある段階と、PR の作業ブランチが `stage-<n>` ならその段階で、`node .ccsdd/gate-checker/dist/gate-check.mjs --stage <n> --root . --record --no-write` を実行する（T6）。どちらも無ければ検査しない
- 判定の PR（`stage-<n>` → main）は、判定者が判定記録の「人の判定」を書くまで `gate-check` が不合格になる。書いて CI が合格したら、判定者がマージする
- ruleset `main` の必須チェックは `core-lock` と `gate-check`。承認の件数は 0（T7）
- `stage-<n>` はマージ後に GitHub の自動削除（`delete_branch_on_merge`）で消える。ruleset `stage` は削除を禁止しない（T8）

## 4. core への追従

core を更新したら、製品リポジトリごとに配り直す。雛形を更新しても、既に作った製品リポジトリには届かない。

1. 製品リポジトリで、リモートの main から作業ブランチを作る（例: `git fetch origin main` → `git switch --no-track -c chore/sync-core origin/main`）
2. core のクローンを main の最新にし（`git switch main` → `git pull --ff-only origin main`）、`scripts/sync-core.sh --target <製品リポジトリのパス>` を実行する。オプションと再実行の挙動は [core の README の「配布」](https://github.com/k3-ccsdd-ecosystem/core#配布)
3. core のクローンで `scripts/sync-core.sh --target <製品リポジトリのパス> --check` を実行し、不一致が 0 件であることを確かめる
4. `.ccsdd/`、`.claude/`、`core.lock` の変更をコミットし、PR を作ってマージする（main は PR 必須）

- sync-core が配るのは `.ccsdd/`、`.claude/`、`core.lock` だけ。`.github/workflows/ci.yml` と `.github/rulesets/` は雛形の変更を手で写す
- `core-lock` は `core.lock` の版の sync-core で照合する（T12）。ci.yml は、core を雛形と同じ版以降に配り直してから写す
- 雛形（template-spec）自身も同じ手順で更新する

## 5. ライセンス

この雛形の [LICENSE](./LICENSE)（MIT、`Copyright (c) 2026 k3-ccsdd-ecosystem`）は雛形のファイルに適用される。製品リポジトリは LICENSE を置かない（全権利保留。D26）。テンプレートから作ると LICENSE もコピーされるので、1 節の 4 で消す。
