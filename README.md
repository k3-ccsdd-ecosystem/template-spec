# template-spec

CCSDD エコシステム（Claude Code を前提にしたスペック駆動開発）の spec リポジトリの雛形。GitHub のテンプレートとして製品の spec リポジトリ（例: `todo-spec`）を作り、段階 1（企画）と段階 2（UX 設計）を `claude -p` で進める。[core](https://github.com/k3-ccsdd-ecosystem/core) の配布物（`.ccsdd/`、`.claude/`、`core.lock`）、成果物ディレクトリ、CI、ruleset の定義を持つ。

製品リポジトリでは、この README を、製品の説明とこの README の手順へのリンクだけを持つ製品の README に書き換え、`docs/decisions-local.md` を消す（「製品リポジトリの作り方」の 5）。

この README の構成:

1. 製品リポジトリの作り方
2. ディレクトリとファイル
3. CI と ruleset
4. core への追従
5. ライセンス

段階の進め方と判定は `.ccsdd/docs/` にある（段階ごとの手順は [`how-to/stages/`](./.ccsdd/docs/how-to/stages/)、段階に共通の操作は [`how-to/common.md`](./.ccsdd/docs/how-to/common.md)、段階ごとの小項目と書く範囲は [`reference/process/stages/`](./.ccsdd/docs/reference/process/stages/)、判定の流れと完了条件は [`reference/process/gates.md`](./.ccsdd/docs/reference/process/gates.md)、gate-checker の使い方は [`reference/tools/gate-checker.md`](./.ccsdd/docs/reference/tools/gate-checker.md)、ID は [`reference/process/ids.md`](./.ccsdd/docs/reference/process/ids.md)）。雛形で置いた暫定の決定は [docs/decisions-local.md](./docs/decisions-local.md)（T 系）。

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
- 利用者の `~/.claude/rules/` に、工程（段階の進め方、成果物の書き方、Issue・PR・コミットの決まり）と食い違う rule を置かない。配る settings は、利用者の `~/.claude/CLAUDE.md` と auto memory を段階の起動で読ませないが、利用者の `~/.claude/rules/` は除かない（core の L501）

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

4. ruleset、マージ後のブランチの自動削除、secret scanning と push protection、外部の貢献者の workflow の承認を適用する。テンプレートからの作成でコピーされるのはファイル（選んだときはブランチも）で、ruleset とリポジトリの設定（`delete_branch_on_merge`、`security_and_analysis`、フォークからの PR の workflow の承認）は引き継がれない。作ったリポジトリのルートで実行する:

   ```bash
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/main.json
   gh api -X POST repos/<組織>/<製品>-spec/rulesets --input .github/rulesets/stage.json
   gh api repos/<組織>/<製品>-spec/rulesets --jq '.[].name'   # main と stage が出る
   gh api -X PATCH repos/<組織>/<製品>-spec -F delete_branch_on_merge=true --jq .delete_branch_on_merge   # true が出る
   gh api -X PATCH repos/<組織>/<製品>-spec -f 'security_and_analysis[secret_scanning][status]=enabled' -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled' --jq '.security_and_analysis.secret_scanning.status, .security_and_analysis.secret_scanning_push_protection.status'   # enabled が 2 行出る
   gh api -X PUT repos/<組織>/<製品>-spec/actions/permissions/fork-pr-contributor-approval -f approval_policy=all_external_contributors
   gh api repos/<組織>/<製品>-spec/actions/permissions/fork-pr-contributor-approval --jq .approval_policy   # all_external_contributors が出る
   ```

5. 雛形から複製された LICENSE と docs/decisions-local.md を消し（`git rm LICENSE docs/decisions-local.md`）、README.md を製品の README に書き換える
6. 雛形の core が最新かを確かめる。2 つのコミットが違えば core が雛形より新しいので、「core への追従」の 2 と 4 の照合のコマンドで core の main を配り直す（T14）。2 の `<版の core のコミット>` には、下のコマンドの 2 行目が出す core の main の先端（40 桁）を渡す:

   ```bash
   grep '"commit"' core.lock
   git ls-remote https://github.com/k3-ccsdd-ecosystem/core refs/heads/main
   ```

7. 作った直後の状態を確かめる。gate-check は、段階 1 の成果物が無いため不合格（終了コード 1）になるのが正しい。段階 1 の成果物がそろうと合格する:

   ```bash
   node .ccsdd/gate-checker/dist/gate-check.mjs --stage 1 --root . --no-write
   CCSDD_DRY_RUN=1 bash .ccsdd/scripts/run-stage.sh 1 1-2   # 起動するコマンドを表示する
   ```

8. 変更をコミットして push し、PR を作る。CI（`core-lock`、`gate-check`）の合格を確かめてマージする。CI の `gate-check` は、判定記録（`gates/gate-<n>.md`）のある段階と、PR を出したブランチが `stage-<n>` のときのその段階だけを検査する。作った直後はどちらも無いため、7 の手元の gate-check が不合格でも、CI の `gate-check` は段階を検査せずに合格する（ログに「判定記録（gates/gate-<n>.md）が無く、作業ブランチも stage-<n> ではないため、成果物と判定記録を検査しない」と出る）:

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
10. 段階 1 を起動する: `bash .ccsdd/scripts/run-stage.sh 1 <小項目 ID>`。小項目の順序と引数は [`.ccsdd/docs/how-to/stages/stage-01.md`](./.ccsdd/docs/how-to/stages/stage-01.md) の「手順の表」、起動のしかたは [`.ccsdd/docs/how-to/common.md`](./.ccsdd/docs/how-to/common.md) の「ヘッドレスの起動」

- 1: この手順は template-spec の main の README で読む。作ったリポジトリの README には手順を残さない（5）
- 2: `stage-<n>` は使わない。`stage-<n>` からの PR は判定の PR として、CI の `gate-check` が判定記録まで検査し、不合格になる（「CI と ruleset」）
- 3: `git restore --source` は、雛形の main に無いファイルを消して、雛形の main と同じ内容にする
- 4: secret scanning は push された秘密情報（トークンや鍵）を検出し、push protection はそれを含む push を拒否する。公開リポジトリは追加の契約なしで使える。設定の変更にはリポジトリの管理者の権限が要る（core の L234）
- 4: 外部の貢献者の承認は、リポジトリのメンバーでない人のフォークからの PR の workflow を、所有者が承認するまで動かさない設定（画面では Settings > Actions > General の「Require approval for all external contributors」。core の L306）
- 5: 製品リポジトリは LICENSE を置かない（全権利保留。D26）。README.md と docs/decisions-local.md は雛形の説明。製品の README は手順を持たず（手順の写しは作った時点のもので古くなるため。core の L328）、次の 2 つだけを書く:
  - 製品の説明: 製品名と 1 文の説明、製品の内容を書く成果物（企画書 `docs/01-planning/concept.md`、制約一覧 `docs/01-planning/constraints.md`）のパス。LICENSE を置かないこと
  - 手順へのリンク: template-spec の main の README（`https://github.com/k3-ccsdd-ecosystem/template-spec/blob/main/README.md`）の「1. 製品リポジトリの作り方」（段階の進め方はその 9・10）と「4. core への追従」。雛形の暫定決定は template-spec の `docs/decisions-local.md` へのリンクにする
- 7: `--no-write` を外すと `gates/gate-1.result.json` が書かれる。この結果はコミットしない
- 8: PR のタイトルは、ID の無い PR の形（`<type>: <要約>`。[`.claude/rules/git-issue-pr.md`](./.claude/rules/git-issue-pr.md)）
- 8: 3 で雛形の main に合わせたコミットがあれば、それも同じ PR に入る。変えたファイルが無ければ（`git status --short` が何も出さず、3 のコミットも無い）、コミットと PR を作らずに 9 へ進む
- 8: CI の結果は、PR の画面の検査の一覧（Checks）でも確かめられる。`gh pr checks --watch` は、PR を作った直後に「no checks reported」と出て終わることがある。そのときは数十秒おいて再び実行する。fail の検査があればマージせず、その検査の詳細（`gh pr checks` の出力の URL）を開いて直し、コミットして push する（push で PR が更新され、CI が再び動く）
- 8: main への PR は、ruleset `main` の必須チェックがすべて合格するまでマージできない
- 9: `run-stage.sh` は作業ツリーの `.claude/` の設定と skill で起動する。マージした後のローカルは、2 の作業ブランチのまま残っている。作業ブランチは、squash merge だと `git branch -d` では消えない（not fully merged）ため `-D` で消す。リモートの作業ブランチは自動削除で消え、その追跡ブランチは `git fetch --prune` で消える

## 2. ディレクトリとファイル

配置の意味は [`.ccsdd/docs/reference/process/common.md`](./.ccsdd/docs/reference/process/common.md) の「パスの書き方」にある製品リポジトリの配置と同じ。この表は変更のしかたを示す。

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
- `gate-check`: `node .ccsdd/gate-checker/dist/gate-check.mjs --pr-check --base <差分の起点> --branch <PR を出すブランチ> --github --root .` を実行する（T6）。main への PR では `--main` を足す。検査する段階（判定記録 `gates/gate-<n>.md` がある段階と、PR の作業ブランチが `stage-<n>` ならその段階。どちらも無ければ検査しない）、失敗と警告の分け方、判定の後の成果物の変更の検査は gate-checker が決める（[`reference/tools/gate-checker.md`](./.ccsdd/docs/reference/tools/gate-checker.md) の「PR ごとの検査」）
  - 差分の起点: PR では base の先端（`HEAD^1`。actions/checkout が取り出す `refs/pull/<番号>/merge` の 1 番目の親）、main への push では push の前のコミット。履歴を読むため、checkout は `fetch-depth: 0`
  - 失敗: PR が変えた段階（成果物の置き場か判定記録を変えた段階）と `stage-<n>` の段階の不合格。main への PR が、判定記録のある段階の成果物を変え、判定記録を変えていないとき（判定の後の成果物の変更は再判定の PR でだけ main に入る）
  - 警告: PR が変えていない段階の不合格は失敗にせず、「再判定が要る段階」として、PR の注釈と実行の要約（Summary）に出す。警告に出た段階は再判定する（「core への追従」の 7）
- 判定の PR（`stage-<n>` → main）は、判定者が判定記録の「人の判定」を書くまで `gate-check` が不合格になる。書いて CI が合格したら、判定者がマージコミットでマージする（GitHub の「Create a merge commit」）。squash と rebase では、判定記録の「対象」のコミットが main の履歴に残らず、以後の `gate-check` が不合格になる（core の L191）
- ruleset `main` の必須チェックは `core-lock` と `gate-check`。承認の件数は 0（T7）
- `stage-<n>` はマージ後に GitHub の自動削除（`delete_branch_on_merge`）で消える。ruleset `stage` は削除を禁止しない（T8）

## 4. core への追従

公開した版（core の [変更履歴](https://github.com/k3-ccsdd-ecosystem/core/blob/main/docs/reference/ecosystem/changelog.md) の 1 件）に上げるとき、製品の spec リポジトリの更新の Issue に書いた版で、上げる製品リポジトリごとに行う。版には、core の配布物と、雛形の変更（雛形の CI が呼ぶ actions の部品の版を含む）が入る。雛形を更新しても、既に作った製品リポジトリには届かない。手順と確かめ方（更新の Issue を作る入口と、閉じる出口を含む）は [`.ccsdd/docs/how-to/common.md`](./.ccsdd/docs/how-to/common.md) の「core への追従」、決まりは [`.ccsdd/docs/reference/process/common.md`](./.ccsdd/docs/reference/process/common.md) の「core への追従」にある。この節は、その手順の番号ごとに、spec で使うコマンドと写すファイルを示す。

1. 追従の作業ブランチを作る:

   ```bash
   git fetch origin main
   git switch --no-track -C chore/sync-core origin/main   # -C: 手元に前の作業ブランチが残っていても作り直す
   ```

2. core のクローンで、更新の Issue に書いた版の core のコミット（40 桁）を表示し、同じコミットを渡して配布スクリプトを実行する。雛形の種類（spec）は `core.lock` から読むので、`--type` は付けない:

   ```bash
   git fetch origin
   git switch --detach <版の core のコミット>   # 配布スクリプトも、版のものを使う
   scripts/sync-core.sh --target <製品リポジトリのパス> --ref <版の core のコミット>
   ```

3. 雛形から写すファイルを、更新の Issue に書いた版の template-spec のコミット（40 桁）から写す。spec で写すのは、「ディレクトリとファイル」で変更のしかたが「雛形に合わせる」のファイル（`.gitignore`、`.gitattributes`、`.github/workflows/ci.yml`、`.github/rulesets/`）だけ。spec に骨組みのファイルは無い:

   ```bash
   git fetch https://github.com/k3-ccsdd-ecosystem/template-spec <版の template-spec のコミット>   # 40 桁。先頭 7 桁では取れない
   git restore --source=FETCH_HEAD --staged --worktree -- .gitignore .gitattributes .github/workflows .github/rulesets
   git status --short   # 雛形と違っていたファイルだけが出る
   ```

4. 配布物を照合してコミットし、PR を作ってマージする。PR の本文に書く事項（core の前の版と新しい版、写した雛形のファイル、写す元の雛形の 40 桁のコミット）は、how-to の「core への追従」の 4 の注記にある。照合は、製品リポジトリで `git add .ccsdd .claude core.lock` を実行してから、core のクローンで行う:

   ```bash
   scripts/sync-core.sh --target <製品リポジトリのパス> --check   # 不一致 0 件
   ```

5. 段階の作業ブランチ `stage-<n>` に main を取り込む:

   ```bash
   git fetch origin
   git switch stage-<n>
   git merge --ff-only origin/stage-<n>   # リモートに stage-<n> があるときだけ。ローカルの stage-<n> をリモートに合わせる
   git merge --no-edit origin/main        # --no-edit: マージコミットのメッセージのエディタを開かない
   git push origin stage-<n>              # リモートに stage-<n> があるときだけ
   ```

6. 作り終えた小項目ごとに機械チェックを行い、不合格の小項目を `bash .ccsdd/scripts/run-stage.sh <n> <小項目 ID>` で起動し直す:

   ```bash
   node .ccsdd/gate-checker/dist/gate-check.mjs --stage <n> --root . --subitem <小項目 ID>
   ```

7. 再判定する。判定の小項目に契機を渡して起動する:

   ```bash
   bash .ccsdd/scripts/run-stage.sh <n> <判定の小項目 ID> "契機: core への追従 <4 の PR の URL>"
   ```

- 1: 4 で作業ブランチの push が拒否されたら（リモートに前の追従の作業ブランチが残っている）、進めずに所有者に報告する
- spec では、how-to の 8（骨組みの取り込み）と 9（構成規約の変更）は行わない（spec に骨組みと構成規約は無い）
- 3: 写した `.github/rulesets/` の定義（`main.json`、`stage.json`）が変わったら、所有者が、追従の PR のマージの後に、ruleset を適用し直す
  - ruleset の ID: `gh api 'repos/<組織>/<製品>-spec/rulesets?includes_parents=false' --jq '.[] | [.id, .name] | @tsv'` の、名前が定義のファイルの名前（`main`、`stage`）と同じ行の ID
  - 適用: `gh api -X PUT repos/<組織>/<製品>-spec/rulesets/<ID> --input .github/rulesets/<名前>.json`
  - 追従の PR のマージの前に適用すると、足した必須チェックの job を持たない workflow の PR が、報告されない必須チェックを待って止まる
- `core-lock` は `core.lock` の版の sync-core で照合する（T12）。`.github/workflows/ci.yml` は、core を雛形と同じ版以降に配り直してから写す
- 製品の README は写さない。手順の写しを持つ製品は、追従の PR のマージの後に、README を「製品リポジトリの作り方」の 5 の形に直す PR を別に出す（追従の PR は配布物と雛形から写すファイルだけを変える）
- 雛形（template-spec）自身も同じ手順で更新する。ただし、更新の Issue は作らず、2 の `<版の core のコミット>` には [core の保守の「版の公開」](https://github.com/k3-ccsdd-ecosystem/core/blob/main/docs/how-to/maintain.md) で決まる core のコミットを渡し、3（雛形から写す）と 5〜7（how-to の 5〜9）は行わない。写す元が雛形自身で、雛形は段階の成果物と作業ブランチを持たないため

## 5. ライセンス

この雛形の [LICENSE](./LICENSE)（MIT、`Copyright (c) 2026 k3-ccsdd-ecosystem`）は雛形のファイルに適用される。製品リポジトリは LICENSE を置かない（全権利保留。D26）。テンプレートから作ると LICENSE もコピーされるので、「製品リポジトリの作り方」の 5 で消す。
