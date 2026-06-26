# kickoff-design-spec

**Claude Code 用のスキル3点セット。** 要件定義 → 設計 → 詳細仕様の順にヒアリング（対話）を行い、「別の AI が、人間にいちいち確認しなくても開発タスクを最後までやり切れる」ドキュメントを生成します。

---

## このスキル群が目指すこと

ふつう AI に開発を頼むと、あいまいな部分を AI が**勝手に埋めて**しまい、「思っていたのと違うものができた」が起こります。

この3スキルは、その逆を目指します。**判断が必要なところは必ず対話で確認し、あいまいさを残さずに確定させてから**ドキュメントを書きます。ゴールは「**重要判断ゼロ**」——つまり、生成されたドキュメントを別の AI に渡せば、その AI が勝手な思い込みで仕様を埋めることなく、最後まで作業を進められる状態です。

---

## 3つのスキルと流れ

3つは「上流から下流へ」とつながっています。前のスキルの成果物を、次のスキルが読み込みます。

```
/kickoff  →  KICKOFF_DOC.md   要件：何を・なぜ作るか（受け入れ条件まで）
   ↓ それを読んで
/design   →  DESIGN_DOC.md    設計：どう作るか・なぜその作り方を選んだか
   ↓ それを読んで
/spec     →  SPEC_DOC.md      詳細仕様：測定可能な数値・条件・文言・テストケース
```

| スキル | やること | 生成物 |
|:--|:--|:--|
| **/kickoff** | 要件定義のヒアリング。何を作るのか、何ができたら完成かを対話で固める | `output/KICKOFF_DOC.md` |
| **/design** | 技術設計のヒアリング。どう作るか・なぜその構造や技術を選ぶかを固める | `output/DESIGN_DOC.md` |
| **/spec** | 詳細仕様のヒアリング。数値・境界・エラー時の動き・テストケースまで固める | `output/SPEC_DOC.md` |

`/kickoff` は単体でも使えます。`/design` は `/kickoff` の成果物が、`/spec` は `/kickoff` と `/design` の成果物が前提です（前提が無いときは、スキル側が「先に /kickoff を実行してください」と案内します）。

---

## 必要なもの

- [Claude Code](https://claude.com/claude-code)（このスキルを動かす土台です）

---

## インストール方法

スキルは、自分のパソコンの `~/.claude/skills/`（Windows は `%USERPROFILE%\.claude\skills\`）というフォルダに置くと、Claude Code が認識します。

### 方法 A：git で取得する

```bash
git clone https://github.com/Yoshiki0423/kickoff-design-spec.git
cp -r kickoff-design-spec/kickoff ~/.claude/skills/
cp -r kickoff-design-spec/design  ~/.claude/skills/
cp -r kickoff-design-spec/spec    ~/.claude/skills/
```

### 方法 B：ZIP でダウンロードする

1. このページ上部の緑色の **「Code」** ボタン → **「Download ZIP」** を押す
2. ダウンロードした ZIP を解凍する
3. 中の `kickoff` `design` `spec` の3フォルダを、`~/.claude/skills/` の中にコピーする

どちらの方法でも、最終的にこうなっていれば OK です：

```
~/.claude/skills/
├─ kickoff/   （SKILL.md と references/ が入っている）
├─ design/
└─ spec/
```

---

## 使い方

Claude Code を起動し、まず `/kickoff` と入力します。あとはスキルの質問に答えていくだけです。

```
/kickoff     対話で要件を固める → output/KICKOFF_DOC.md ができる
/design      対話で設計を固める → output/DESIGN_DOC.md ができる
/spec        対話で詳細仕様を固める → output/SPEC_DOC.md ができる
```

生成物は、Claude Code を起動したフォルダの `output/` の中に作られます。

---

## 中身の構成

各スキルは「本体（`SKILL.md`）」＋「参照ファイル（`references/`）」でできています。本体には手順だけを書き、確認項目の一覧・チェックリスト・出力テンプレートなどの固定情報は `references/` に分け、必要になったときだけ読み込む形（progressive disclosure）にしています。

```
kickoff/
├─ SKILL.md
└─ references/
   ├─ confirmation-checklist.md     確認項目・終了条件
   ├─ completeness-9-aspects.md     数値・期間などの完全性チェック10観点
   ├─ characteristic-profiles.md    対象の特性から検討領域を導くカタログ
   ├─ independent-reviewer-prompt.md 別エージェントによる網羅チェック用
   ├─ nasa-forbidden-words.md       あいまい語（NASA 失格語）リスト
   └─ output-template.md            生成ドキュメントのテンプレート
```

`design/` `spec/` も同じ構成で、それぞれ固有の参照ファイル（`design-viewpoints.md` / `detail-spec-5-areas.md`）を持ちます。

---

## 参考：このスキルがどう作られたか（開発の背景資料）

> ⚠️ ここから先は「使い方」ではなく、**このスキル群をどんなゴール・合格基準で開発したか**の記録です。スキルを試すだけなら読む必要はありません。設計思想や仕組みに興味がある方向けの参考資料です。

- [docs/GOAL.md](docs/GOAL.md) — 開発のゴール・合格基準・制約（「何を達成すれば完成とみなすか」を定義したもの）
- [docs/references/](docs/references/) — GOAL.md から参照される、別エージェントによる査読の評価軸（`review-axes.md`）と EVAL シナリオの要件（`eval-scenario-requirements.md`）

---

## ライセンス

[MIT License](LICENSE) です。作者表示（`Yoshiki0423`）を残せば、誰でも自由に使用・改変・再配布できます。
