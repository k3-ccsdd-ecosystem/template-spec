# template-spec の暫定決定

template-spec v0.1 の構築で、管理リポジトリの決定事項（D 系）と core の暫定決定（core の `docs/explanation/decisions-local.md`、L 系）に書かれていない部分を埋めた暫定の決定。拒否・変更の提案は、該当する番号を挙げて、改善提案として core の Issue（ラベル `backlog`。core の決定 L417）に積む。

この文書は、GitHub のテンプレートから作った製品リポジトリにもコピーされる。製品リポジトリでは消してよい。

この文書の構成:

1. 配布物と成果物ディレクトリ
2. CI
3. ruleset
4. ライセンス
5. 製品リポジトリの作成

表の「関連」は関係する上位の決定、「見直し」は決定を見直す時期。理由は各表の下に番号ごとに書く。

## 1. 配布物と成果物ディレクトリ

| # | 決定 | 関連 | 見直し |
|---|---|---|---|
| T1 | 雛形の配布物は core の main のコミットから配る | D4、L23 | core が版のタグを付けたとき |
| T2 | 成果物ディレクトリには `.gitkeep` だけを置く | L1、L2 | PoC-1 の振り返り |
| T3 | `.gitignore` に `.claude/settings.local.json` と `.env` 系も入れる | L55、D18 | — |

- T1: core にタグが無く、`core.lock` の `commit` で版を特定できる。`core.lock` の `ref` には core のブランチ名 `main` が記録される
- T2: 置くのは末端の `docs/01-planning/`、`docs/02-ux/stories/`、`gates/`。README を置くと gate-checker が ID の検出に読む（`docs/01-planning/**/*.md`、`docs/02-ux/**/*.md`）。テンプレートのコピーを置くと、skill が `.ccsdd/templates/` から成果物を作る手順と重なり、条件付きの成果物（1-5 現状調査報告）まで置くことになる
- T3: 個人設定は利用者ごとに違い、配布物でもない（`sync-core --check` も照合から除く）。`.env` 系は core の `.gitignore` と同じ

## 2. CI

| # | 決定 | 関連 | 見直し |
|---|---|---|---|
| T4 | CI は job `core-lock` と `gate-check` の 2 つ。npm を使わず Node.js 24 で動かす（`gate-check` は配布済みの dist、`core-lock` は core の sync-core） | D12、L18、L45 | — |
| T5 | 廃止（T12 に置き換え） | — | — |
| T6 | 検査する段階は「判定記録がある段階」と「PR の作業ブランチ `stage-<n>` の n」 | D9、L16、L19 | PoC-1 の振り返り |
| T12 | `core-lock` は、`core.lock` の `commit` の core を CI で取得し、その `scripts/sync-core.sh --check` で配布物を照合する | D4、D5、L69 | — |

- T4: job 名は ruleset の必須チェックの名前になる（T7）。actions は core の CI と同じ SHA で固定する
- T6: 判定の PR は作業ブランチ `stage-<n>` から出る（L16、ccsdd-gate skill の手順）。PR のタイトルと本文は人が編集でき、ブランチ名の方が手順で固定されている。判定記録がある段階も検査すると、core の更新や後の段階の PR で、前の段階が完了条件を満たさなくなったことを検出できる。どちらにも当たらなければ検査せず、job は合格にする
- T12: 照合の規則（hash、実行権限、過不足、照合から除くパス）を core の 1 か所に置き、手元の `--check` と CI を同じ検査にする。配った版の sync-core を使うため、core の更新で既存の製品リポジトリの CI は変わらない。取得元の `k3-ccsdd-ecosystem/core` は workflow に固定し、workflow と `core.lock` は Edit の deny（L50）で守られる。`--check` を持たない版（`1ee784f` より前）の core を配った製品リポジトリでは動かない

## 3. ruleset

| # | 決定 | 関連 | 見直し |
|---|---|---|---|
| T7 | `main`: 削除と force push の禁止、PR 必須（承認 0 件）、必須チェック（`core-lock`、`gate-check`） | D9、D12、D18 | 判定者が複数になったとき |
| T8 | `stage-*`: force push の禁止だけ。削除は GitHub の自動削除に任せ、PR 必須にしない | D12、D27、L47、L48 | — |
| T9 | bypass を置かない。マージ後の `stage-<n>` は自動削除される | D9、D18、D27 | — |
| T10 | ruleset の定義を `.github/rulesets/` に JSON で置き、製品リポジトリで `gh api` で適用する | D4、D12 | v0.2（CI 上の実行基盤） |

- T7: 判定はマージで確定し、マージは人が行う（D9）。縦断の `claude -p` は人の GitHub アカウントで PR を作るため、承認を 1 件以上にすると作成者本人は承認できずマージできない
- T8: 段階の skill は `stage-<n>` に直接 push し、PR は判定の skill が作る（L37）。PR 必須にすると縦断が止まる。削除の禁止を置くと、マージ後の自動削除（`delete_branch_on_merge`、D27）が妨げられる。`--delete`・`-d` 形式の削除は settings.json の deny で止まる（L48）。`git push origin :<ブランチ>` 形式は止まらないが、ブランチの履歴は PR に残るため許容する
- T9: 縦断の `claude -p` は人と同じアカウントで動くため、bypass を置くと AI も規則を回避できる
- T10: テンプレートから作ったリポジトリには ruleset がコピーされない。雛形と同じ定義を手で写さずに適用できる

## 4. ライセンス

| # | 決定 | 関連 | 見直し |
|---|---|---|---|
| T11 | 雛形の LICENSE は MIT（`Copyright (c) 2026 k3-ccsdd-ecosystem`）。製品リポジトリは LICENSE を置かず、作成時（1-1）に消す | D26、L56 | — |

- T11: テンプレートから作ると LICENSE もコピーされる。製品リポジトリ（具体的なサービスの実装を持つもの）は全権利保留とする（D26）

## 5. 製品リポジトリの作成

| # | 決定 | 関連 | 見直し |
|---|---|---|---|
| T13 | 1-1 の仕上げ（LICENSE の削除、雛形の説明の書き換え、core の配り直し）は、リモートの main から作る作業ブランチ `init/<製品>-spec` で行い、PR でマージする | D12、L16、T6、T7 | — |
| T14 | 製品リポジトリの作成時に、`core.lock` の `commit` が core の main と違えば、core の main を配り直す | D4、T1 | core が版のタグを付けたとき |
| T15 | README の「製品リポジトリの作り方」に、前提の確かめ方（`gh auth status`、確かめた版の Claude Code 2.1.195 と `claude --version`）と、作業ブランチのコミット・push・PR の作成・CI の確かめ方・マージのコマンドと期待する結果を書く | L199、L201 | 起動の動きに依る core の変更のとき |

- T13: main は PR 必須（T7）。`stage-<n>` からの PR は CI が判定記録まで検査するため（T6）、判定記録の無い 1-1 では不合格になる
- T14: 雛形は core の main から配る（T1）が、core の更新に雛形の追従が遅れることがある。core にタグが無いため、新旧はコミットの一致で判断する。配り直した版で CI が合格することは 1-1 の PR で確かめる
- T15: 人が README だけで 1-1 を終えられるようにする（core の L121、L201）。確かめた版は 3 つの雛形で同じ値にする（core の L199）
