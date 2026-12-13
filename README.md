# template-spec

CCSDD エコシステム（Claude Code を前提にしたスペック駆動開発）の spec リポジトリの雛形。GitHub のテンプレートとして製品の spec リポジトリ（例: `todo-spec`）を作り、段階 1（企画）と段階 2（UX 設計）を `claude -p` で進める。[core](https://github.com/k3-ccsdd-ecosystem/core) の配布物（`.ccsdd/`、`.claude/`、`core.lock`）、成果物ディレクトリ、CI、ruleset の定義を持つ。

製品リポジトリでは、この README を製品の README に書き換え、`docs/decisions-local.md` を消す（「製品リポジトリの作り方」の 5）。

この README の構成:

1. 製品リポジトリの作り方
2. ディレクトリとファイル
3. CI と ruleset
4. core への追従
5. ライセンス

段階の進め方と判定は `.ccsdd/docs/` にある（段階ごとの小項目は [`stages/`](./.ccsdd/docs/stages/)、判定の流れと完了条件は [`gates.md`](./.ccsdd/docs/gates.md)、gate-checker の使い方は [`gate-checker.md`](./.ccsdd/docs/gate-checker.md)、ID は [`ids.md`](./.ccsdd/docs/ids.md)）。雛形で置いた暫定の決定は [docs/decisions-local.md](./docs/decisions-local.md)（T 系）。

## 1. 製品リポジトリの作り方

段階 1 の小項目 1-1 に当たり、人が行う。core を配り直すときは core のクローンも使う（「core への追従」）。

前提（手順の前に、端末で確かめる）:

| 前提 | 確かめるコマンド | 期待する結果 |
|---|---|---|
| git | `git --version` | 版が出る |
| gh（組織の管理者のアカウントで認証済み） | `gh auth status` | `Logged in to github.com account <アカウント>` の行が出る |
| Node.js 24 以上 | `node --version` | `v24` 以上の版が出る |
| Claude Code（確かめた版: 2.1.195） | `claude --version` | `2.1.195 (Claude Code)` が出る |

- gh が認証されていなければ `gh auth login` で認証する
- Claude Code の確かめた版は、段階の起動（`run-stage.sh` と対話の入口）の動きを確かめた版。違う版でも使えるが、skill の読み込みや settings の読まれ方が違う動きに会ったら、版の差を疑う（core の L199）

1. GitHub のテンプレートからリポジトリを作り、clone してそのルートに移る。組織が Free プランなら、ruleset を使うために公開リポジトリにする（D12）。Web の画面から作ったときや clone していないときは `gh repo clone <組織>/<製品>-spec` で clone する:

   ```bash
   gh repo create <組織>/<製品>-spec --template k3-ccsdd-ecosystem/template-spec --public --clone
   cd <製品>-spec
   ```

2. 1-1 の仕上げに使う作業ブランチ `init/<製品>-spec` を、リモートの main から作る（T13）:

   ```bash
   git fetch origin main
   git switch --no-track -c init/<製品>-spec origin/main
   ```

3. 雛形の main に合わせる。作ったリポジトリは作った時点の雛形の写しで、その後の雛形の更新（ci.yml、ruleset の定義、README など）は `core.lock` では分からない。差が無ければ次へ進む:

   ```bash
   git fetch https://github.com/k3-ccsdd-ecosystem/template-spec main
   git diff --stat HEAD FETCH_HEAD                         # 何も出なければ差は無い
   git restore --source=FETCH_HEAD --staged --worktree .   # 差があれば、この行と次の行で雛形の main に合わせる
   git commit -m "chore: 雛形 template-spec の main（$(git rev-parse --short FETCH_HEAD)）に合わせる"
   ```

4. ruleset、マージ後のブランチの自動削除、secret scanning と push protection を適用する。テンプレートからの作成でコピーされるのはファイル（選んだときはブランチも）で、ruleset とリポジトリの設定（`delete_branch_on_merge`、`security_and_analysis`）は引き継がれない。作ったリポジトリのルートで実行する:

   ```bash
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/main.json
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/stage.json
   gh api repos/<組織>/<製品>-spec/rulesets --jq '.[].name'   # main と stage が出る
   gh api -X PATCH repos/<組織>/<製品>-spec -F delete_branch_on_merge=true --jq .delete_branch_on_merge   # true が出る
   gh api -X PATCH repos/<組織>/<製品>-spec -f 'security_and_analysis[secret_scanning][status]=enabled' -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled' --jq '.security_and_analysis.secret_scanning.status, .security_and_analysis.secret_scanning_push_protection.status'   # enabled が 2 行出る
   ```

5. 雛形から複製された LICENSE と docs/decisions-local.md を消し（`git rm LICENSE docs/decisions-local.md`）、README.md を製品の README に書き換える
6. 雛形の core が最新かを確かめる。2 つのコミットが違えば core が雛形より新しいので、「core への追従」の 2・3 の手順で core の main を配り直す（T14）:

   ```bash
   grep '"commit"' core.lock
   git ls-remote https://github.com/k3-ccsdd-ecosystem/core refs/heads/main
   ```

7. 作った直後の状態を確かめる。gate-check は、段階 1 の成果物が無いため不合格（終了コード 1）になるのが正しい。段階 1 の成果物がそろうと合格する:

   ```bash
   node .ccsdd/gate-checker/dist/gate-check.mjs --stage 1 --root . --no-write
   CCSDD_DRY_RUN=1 bash .ccsdd/scripts/run-stage.sh 1 1-2   # 起動するコマンドを表示する
   ```

8. 変更をコミットして push し、PR を作る。CI（`core-lock`、`gate-check`）の合格を確かめてマージする:

   ```bash
   git status --short                         # 変えたファイルが出る（LICENSE と docs/decisions-local.md の削除、README.md、配り直したときの .ccsdd/ .claude/ core.lock）
   git add -A
   git commit -m "chore: <製品>-spec を雛形から初期化する"
   git push -u origin init/<製品>-spec        # 「* [new branch] init/<製品>-spec -> init/<製品>-spec」が出る
   gh pr create --base main --head init/<製品>-spec --title "chore: <製品>-spec を雛形から初期化する" --body "雛形 template-spec から初期化する（1-1）"   # PR の URL が出る
   gh pr checks --watch                       # すべての検査が pass になって終わる（終了コード 0）
   gh pr merge --squash                       # 「Squashed and merged pull request」が出る
   ```
9. ローカルの main に切り替えて最新にし、2 の作業ブランチを消す（`git switch main` → `git pull --ff-only origin main` → `git branch -D init/<製品>-spec`）
10. 段階 1 を起動する: `bash .ccsdd/scripts/run-stage.sh 1 <小項目 ID>`。小項目の順序と引数は [`.ccsdd/docs/stages/stage-01.md`](./.ccsdd/docs/stages/stage-01.md) の「作業の進め方」、起動の仕組みは [core の README の「段階の実行」](https://github.com/k3-ccsdd-ecosystem/core#段階の実行)

- 1: この手順は template-spec の main の README で読む。作ったリポジトリの README は作った時点の写しで、古いことがある
- 2: `stage-<n>` は使わない。`stage-<n>` からの PR は判定の PR として、CI の `gate-check` が判定記録まで検査し、不合格になる（「CI と ruleset」）
- 3: `git restore --source` は、雛形の main に無いファイルを消して、雛形の main と同じ内容にする
- 4: secret scanning は push された秘密情報（トークンや鍵）を検出し、push protection はそれを含む push を拒否する。公開リポジトリは追加の契約なしで使える。設定の変更にはリポジトリの管理者の権限が要る（core の L234）
- 5: 製品リポジトリは LICENSE を置かない（全権利保留。D26）。README.md と docs/decisions-local.md は雛形の説明。製品の README は、この README を次のように書き換えて作る:
  - 冒頭: 製品名と 1 文の説明、製品の内容を書く成果物（企画書 `docs/01-planning/concept.md`、制約一覧 `docs/01-planning/constraints.md`）のパス。雛形の暫定決定は template-spec の `docs/decisions-local.md` へのリンクにする
  - 「製品リポジトリの作り方」: 段階の進め方（この節の 9・10）
  - ほかの節: 雛形だけの記述を除いて残す。「ディレクトリとファイル」の表から `docs/decisions-local.md` と `LICENSE` の行を、「core への追従」から雛形自身の更新の注記を除き、「ライセンス」は LICENSE を置かないことだけにする。「core への追従」には、手順の更新の確かめ先として template-spec の README の「core への追従」へのリンクを添える
- 7: `--no-write` を外すと `gates/gate-1.result.json` が書かれる。この結果はコミットしない
- 8: PR のタイトルは、ID の無い PR の形（`<type>: <要約>`。[`.claude/rules/git-issue-pr.md`](./.claude/rules/git-issue-pr.md)）
- 8: 3 で雛形の main に合わせたコミットがあれば、それも同じ PR に入る。変えたファイルが無ければ（`git status --short` が何も出さず、3 のコミットも無い）、コミットと PR を作らずに 9 へ進む
- 8: CI の結果は、PR の画面の検査の一覧（Checks）でも確かめられる。`gh pr checks --watch` は、PR を作った直後に「no checks reported」と出て終わることがある。そのときは数十秒おいて再び実行する。fail の検査があればマージせず、その検査の詳細（`gh pr checks` の出力の URL）を開いて直し、コミットして push する（push で PR が更新され、CI が再び動く）
- 8: main への PR は、ruleset `main` の必須チェックがすべて合格するまでマージできない
- 9: `run-stage.sh` は作業ツリーの `.claude/` の設定と skill で起動する。マージした後のローカルは、2 の作業ブランチのまま残っている。作業ブランチは、squash merge だと `git branch -d` では消えない（not fully merged）ため `-D` で消す。リモートの作業ブランチは自動削除で消え、その追跡ブランチは `git fetch --prune` で消える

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
| `.gitignore`、`.gitattributes` | git の除外と属性 | 雛形に合わせる |
| `.github/workflows/ci.yml` | CI | 雛形に合わせる |
| `.github/rulesets/` | ruleset の定義 | 雛形に合わせる |
| `docs/decisions-local.md` | 雛形の暫定決定 | 製品リポジトリでは消す |
| `LICENSE` | 雛形のライセンス（MIT） | 製品リポジトリでは消す |

- `.ccsdd/`、`.claude/`、`core.lock` は core から配る。CI が手の変更を検出する（「CI と ruleset」）。直したい点は core へ Issue か PR を出す（D5）
- `.ccsdd/runs/` は `run-stage.sh` の結果 JSON と判定の PR 本文の置き場で、コミットしない（`.gitignore` に入れてある）
- 各ディレクトリの `.gitkeep` は、空のディレクトリを git に残すための空ファイル

## 3. CI と ruleset

| 名前 | 種類 | 内容 |
|---|---|---|
| `core-lock` | CI の job（actions の部品 `core-lock` を呼ぶ） | 配布物と `core.lock` の一致 |
| `gate-check` | CI の job（actions の部品 `gate-check` を呼ぶ） | 成果物と判定記録の検査、判定の後の成果物の変更の検査 |
| `main` | ruleset | 削除・force push の禁止、PR 必須、必須チェック |
| `stage` | ruleset | `stage-*` の force push の禁止 |

- actions の部品: job の中の手順は [actions](https://github.com/k3-ccsdd-ecosystem/actions) の部品にあり、`.github/workflows/ci.yml` が 40 桁のコミット SHA で固定して呼ぶ。workflow には、トリガー、権限、job の名前、リポジトリの checkout だけが残る。部品の入力と版の上げ方は actions の README

- `core-lock`: `core.lock` の `commit` の core を取得し、その `scripts/sync-core.sh --check` で、`.ccsdd/` と `.claude/` の配布物（`runs/` を除く）を `core.lock` と照合する（hash、実行権限、ファイルの過不足。T12）
- `gate-check`: `node .ccsdd/gate-checker/dist/gate-check.mjs --pr-check --base <差分の起点> --branch <PR を出すブランチ> --github --root .` を実行する（T6）。main への PR では `--main` を足す。検査する段階（判定記録 `gates/gate-<n>.md` がある段階と、PR の作業ブランチが `stage-<n>` ならその段階。どちらも無ければ検査しない）、失敗と警告の分け方、判定の後の成果物の変更の検査は gate-checker が決める（[`gate-checker.md`](./.ccsdd/docs/gate-checker.md) の「PR ごとの検査」）
  - 差分の起点: PR では base の先端（`HEAD^1`。actions/checkout が取り出す `refs/pull/<番号>/merge` の 1 番目の親）、main への push では push の前のコミット。履歴を読むため、checkout は `fetch-depth: 0`
  - 失敗: PR が変えた段階（成果物の置き場か判定記録を変えた段階）と `stage-<n>` の段階の不合格。main への PR が、判定記録のある段階の成果物を変え、判定記録を変えていないとき（判定の後の成果物の変更は再判定の PR でだけ main に入る）
  - 警告: PR が変えていない段階の不合格は失敗にせず、「再判定が要る段階」として、PR の注釈と実行の要約（Summary）に出す。警告に出た段階は再判定する（「core への追従」の 8）
- 判定の PR（`stage-<n>` → main）は、判定者が判定記録の「人の判定」を書くまで `gate-check` が不合格になる。書いて CI が合格したら、判定者がマージコミットでマージする（GitHub の「Create a merge commit」）。squash と rebase では、判定記録の「対象」のコミットが main の履歴に残らず、以後の `gate-check` が不合格になる（core の L191）
- ruleset `main` の必須チェックは `core-lock` と `gate-check`。承認の件数は 0（T7）
- `stage-<n>` はマージ後に GitHub の自動削除（`delete_branch_on_merge`）で消える。ruleset `stage` は削除を禁止しない（T8）

## 4. core への追従

core を更新したとき、または雛形の CI が呼ぶ actions の部品の版を上げたとき、製品リポジトリごとに次の手順を行う。部品の版だけを上げたときも同じ手順で、2 で変わるファイルは無く、4 で CI の定義が雛形の版に置き換わる。雛形を更新しても、既に作った製品リポジトリには届かない。

1. 製品リポジトリで、リモートの main から追従の作業ブランチ（`stage-<n>` 以外の名前）を作る（例: `git fetch origin main` → `git switch --no-track -c chore/sync-core origin/main`）
2. core のクローンを main の最新にし（`git switch main` → `git pull --ff-only origin main`）、`scripts/sync-core.sh --target <製品リポジトリのパス> --ref main` を実行する。オプションと再実行の挙動は [core の README の「配布」](https://github.com/k3-ccsdd-ecosystem/core#配布)
3. 製品リポジトリで `git add .ccsdd .claude core.lock` を実行してから、core のクローンで `scripts/sync-core.sh --target <製品リポジトリのパス> --check` を実行し、不一致が 0 件であることを確かめる
4. 雛形から写すファイルを写す。「ディレクトリとファイル」の変更のしかたが「雛形に合わせる」のファイルを雛形の版で置き換える。変更をコミットし、PR を作ってマージする（main は PR 必須）
5. 段階の作業ブランチ `stage-<n>` があれば、4 のマージの後に、`stage-<n>` にリモートの main を取り込む。リモートに `stage-<n>` があれば push する:

   ```bash
   git fetch origin
   git switch stage-<n>
   git merge --ff-only origin/stage-<n>   # リモートに stage-<n> があるときだけ。ローカルの stage-<n> をリモートに合わせる
   git merge --no-edit origin/main
   git push origin stage-<n>              # リモートに stage-<n> があるときだけ
   ```

6. 5 の後に、成果物を作り終えた小項目ごとに、次の機械チェックを実行する:

   ```bash
   node .ccsdd/gate-checker/dist/gate-check.mjs --stage <n> --root . --subitem <小項目 ID>
   ```

7. 6 の機械チェックで不合格になった小項目を `run-stage.sh` で起動し直して、成果物を作り直す
8. 4 の PR の `gate-check` が「再判定が要る段階」に出した段階を再判定する。判定の小項目に契機を渡して起動する（`bash .ccsdd/scripts/run-stage.sh <n> <判定の小項目 ID> "契機: core への追従 <4 の PR の URL>"`）。進め方は [`.ccsdd/docs/stages/README.md`](./.ccsdd/docs/stages/README.md) の「再判定」

- 追従の PR は、配布物と雛形から写すファイルだけを変え、成果物と判定記録を変えない。判定済みの段階が新しい完了条件に不合格でも、`gate-check` はその段階を失敗にせず警告に出すので、追従の PR はマージできる（「CI と ruleset」）
- 2: sync-core が配るのは `.ccsdd/`、`.claude/`、`core.lock` だけ。`--ref main` で、`core.lock` の `ref` に `main` を記録する。省くと、core のクローンの今のブランチ名（detached HEAD ではコミット）が入る。配った版は `commit` で照合する（`core-lock` も `commit` の版の core を取得する）
- 3: `--check` は、git の index に無い配布物を不一致にする（コミットに入らないため）
- 5: 段階 1・2 の作業ブランチは、判定の PR を作るまでリモートに無いことがある。手元にだけある `stage-<n>` は、手元で取り込み、push しない。rebase と force push はしない（ruleset `stage` は force push を禁じる。マージコミットの push は禁じない）
- 5: `--no-edit` は、マージコミットのメッセージを既定のまま使う。付けないと、人の端末ではメッセージのエディタが開く
- 6: 取り込んだ直後は、古い形の成果物が残るため、機械チェックが不合格になることがある。小項目を指定しない機械チェックは、まだ行っていない小項目の成果物も無いもの（`file.missing`）として不合格にするため、この不合格と見分けられない。`--subitem` は、合否をその小項目の成果物とその中の ID の指摘だけで決めるので、作り終えた小項目の不合格は、すでに作った成果物が core の変更に合わなくなったことを示す
- 6: `--subitem` に渡せるのは成果物の小項目だけで、ほかの ID では成果物の小項目の一覧を出して終わる（終了コード 2）。`--subitem` は結果 JSON を書かず、判定でだけ行う検査を行わない。段階の成果物をすべて作り終えていれば、`--subitem` の代わりに `--no-write` を付けて段階全体を検査してよい
- 7: 成果物の小項目は、起動し直すと現在のインプットから作り直して上書きする（[`.ccsdd/docs/stages/README.md`](./.ccsdd/docs/stages/README.md) の「作り直し」）
- 7: 機械チェックに合格しても、成果物がテンプレートから写す文（人が行う手順の文、欄の名前、コマンド、URL）が 4 の PR で変わったら、その成果物の小項目を起動し直す。4 の PR の差分（`.ccsdd/templates/`）で確かめる。成果物を手で直さない（core の L237）
- 8: 「再判定が要る段階」の警告の確かめ方は [`.ccsdd/docs/stages/README.md`](./.ccsdd/docs/stages/README.md) の「core への追従」の 7。`gh run view <実行 ID>` の実行 ID は、`gh pr checks` の出力の URL の `runs/` の次の数字。注釈は「段階 <n>（GATE-<n> …）の成果物か判定記録が、今の完了条件に不合格…」と出る
- 8: 契機が複数あるときは、`契機:` の後に、契機ごとに「<契機の種類> <URL か理由>」を ` / `（前後に半角の空白）で区切って並べる（例: `"契機: core への追従 <4 の PR の URL> / 入力の更新 <Issue の URL>"`。core の L227）
- `core-lock` は `core.lock` の版の sync-core で照合する（T12）。ci.yml は、core を雛形と同じ版以降に配り直してから写す
- 雛形（template-spec）自身も同じ手順で更新する

## 5. ライセンス

この雛形の [LICENSE](./LICENSE)（MIT、`Copyright (c) 2026 k3-ccsdd-ecosystem`）は雛形のファイルに適用される。製品リポジトリは LICENSE を置かない（全権利保留。D26）。テンプレートから作ると LICENSE もコピーされるので、「製品リポジトリの作り方」の 5 で消す。
