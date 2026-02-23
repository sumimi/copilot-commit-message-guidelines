<!--
---
number: 003
id: copilot-commit-message-guidelines
slug: copilot-commit-message-guidelines

title: "Copilot Commit Message Guidelines"

subtitle_ja: "GitHub Copilot を活用したコミットメッセージ品質向上ガイド"
subtitle_en: "Commit Message Quality Guidelines with GitHub Copilot"

description_ja: "GitHub Copilot と Git の標準機能を組み合わせ、チームで一貫した高品質なコミットメッセージを実現するためのガイド"
description_en: "A practical guide to achieve consistent and high-quality commit messages using GitHub Copilot and Git standard features"

category_ja:
  - 開発プロセス
category_en:
  - Development Process

difficulty: 0

tags:
  - git
  - github-copilot
  - commit-message
  - team-development

repo_url: "https://github.com/sumimi/copilot-commit-message-guidelines"
demo_url: ""

hub: true
---
-->

# Copilot Commit Message Guidelines

![GitHub Repo stars](https://img.shields.io/github/stars/sumimi/copilot-commit-message-guidelines?style=social)
![GitHub forks](https://img.shields.io/github/forks/sumimi/copilot-commit-message-guidelines?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/sumimi/copilot-commit-message-guidelines)
![GitHub license](https://img.shields.io/github/license/sumimi/copilot-commit-message-guidelines)

チームで開発を続けると、コミットメッセージの書き方は人によってばらつきます。  
型の有無、絵文字の使い方、日本語か英語か——ルールを決めても、周知・維持が難しい...😅

本ガイドでは、**2つのファイルを置くだけ**でその揺らぎを抑制します。

| ファイル                          | 役割                                          |
| --------------------------------- | --------------------------------------------- |
| `.github/copilot-instructions.md` | GitHub Copilot にフォーマットを指示する       |
| `.gitmessage`                     | `git commit` 時にフォーマットを人間に提示する |

GitHub Copilot（以降、Copilot）がメッセージを生成する際、`copilot-instructions.md` の記述に従います。  
`.gitmessage` は人間の確認と手書き時のガイドになります。  
この二重構造により、**AI 生成・手書きどちらのルートでも揺らぎを防ぎます。**

---

## 🔧 仕組みの概要

コミットメッセージの生成には **2つのルート**があります。

### ルート A：Copilot による自動生成（推奨）

1. 変更ファイルをステージする（Source Control パネルの `+` ボタン、または `git add`コマンド）
2. VS Code の Source Control パネルを開く（`Ctrl+Shift+G`）
3. メッセージ入力欄右の ✨ ボタン（コミット メッセージの生成）をクリック
   - Copilot が**ステージ済みの差分**（`git diff --cached` 相当）を読み取り、`copilot-instructions.md` のフォーマット指示に従ってメッセージの下書きを生成します
4. 生成された内容を確認・修正してコミット

   > Note: VS Code の Source Control パネル上部にある ✨ ボタン。クリックするとステージ済みの差分をもとに Copilot がメッセージの下書きを生成します。
   > ![VS Code Source Control パネルの ✨ ボタン](docs/images/vscode-source-control-generate.png)

### ルート B：手書き（ターミナル）

1. 変更ファイルをステージする

   ```bash
   git add <ファイル>   # 個別に指定
   git add -A          # 全ファイルをまとめてステージ
   ```

   > ⚠️ `git commit` の前に `git add` でファイルをステージしていないと、コミットは実行されません。

2. `git commit` を実行する — エディタが開き `.gitmessage` のテンプレートが表示される
3. テンプレートを参照しながらメッセージを手書きし、保存・終了してコミット完了

Copilot が `copilot-instructions.md` を参照するため、**誰が ✨ ボタンを押しても同じフォーマット**の下書きが得られます。  
`.gitmessage` は手書き時のリファレンスおよび Copilot 出力の確認の場になります。

---

## 📂 2つのリソース

### `.github/copilot-instructions.md` — Copilot への指示

このファイルに記述したルールを、Copilot は自動的に参照します。  
コミットメッセージのフォーマット・タイプ一覧・Gitmoji の対応表を記述しておくことで、  
Copilot が生成するメッセージがそのルールに沿ったものになります。

生成されるフォーマット:

```
<type>: :<emoji>: <1文の日本語で説明>
```

生成例:

```
feat: :sparkles: プロジェクト検索機能を追加
fix: :bug: 一覧画面の表示エラーを修正
docs: :memo: READMEを更新
```

> ⚠️ **`.github` は GitHub 専用のディレクトリではありません**  
> このディレクトリ名は Copilot 側の仕様（参照パス）です。  
> Copilot はホスティング先に関係なく**ローカルに存在するファイルを参照**するため、  
> GitLab・Azure DevOps Repos など GitHub 以外の環境でも同様に機能します。

### `.gitmessage` — 人間向けのテンプレート

Git の標準機能 `commit.template` を利用したコミットメッセージのテンプレートです。  
`git commit` 実行時にエディタへ自動表示され、**手書き時のガイドおよび Copilot 出力の確認の場**になります。

**Git 標準機能**であるため、ホスティング環境を問わず利用できます。

### `.vscode/settings.json` — コミットメッセージ生成専用の指示（任意）

`copilot-instructions.md` はすべての Copilot 操作に広く適用されますが、  
**`github.copilot.chat.commitMessageGeneration.instructions`** を使うと、  
✨ ボタンによるコミットメッセージ生成に**のみ**適用される指示を追加できます。

**両者は「優先/上書き」ではなく「加算」で動作します。**  
Copilot は両方の指示を組み合わせてメッセージを生成します。  
`copilot-instructions.md` を主とする場合、`settings.json` 側は**フォーマットを再定義せず、従うことを強調する補強役**に留めるのが最適です。

```jsonc
// .vscode/settings.json
{
    // フォーマットの再定義ではなく、copilot-instructions.md への準拠を強調する
    "github.copilot.chat.commitMessageGeneration.instructions": [
        {
            "text": "コミットメッセージは copilot-instructions.md に定義されたフォーマットに厳密に従ってください。形式に合わない出力は不可とします。"
        }
    ]
}
```

> 📝 **既存の `.vscode/settings.json` がある場合**  
> ファイルを丸ごと置き換えず、既存の `{}` 内の末尾に `github.copilot.chat.commitMessageGeneration.instructions` のキーと値を追記してください。

| 設定手段                               | 適用範囲               | 役割                                                   |
| -------------------------------------- | ---------------------- | ------------------------------------------------------ |
| `copilot-instructions.md`              | すべての Copilot 操作  | **主**：フォーマット定義・タイプ一覧・Gitmoji 対応表   |
| `commitMessageGeneration.instructions` | ✨ ボタンによる生成のみ | **補強**：`copilot-instructions.md` への準拠を強調する |

> ⚠️ `settings.json` 側でフォーマットを再定義すると、`copilot-instructions.md` との矛盾が生じる可能性があります。定義の変更は `copilot-instructions.md` のみで行い、`settings.json` は準拠の強調だけに使うことを推奨します。

---

## ⚙️ セットアップ

### 1. ファイルを配置する（リポジトリに 1 回）

```
.github/copilot-instructions.md   # 本リポジトリの内容をそのままコピー
.gitmessage                       # 本リポジトリの内容をそのままコピー
```

### 2. テンプレートを有効化する（利用者全員が 1 回実行）

このリポジトリを利用する **全利用者が最初に実行してください**。

```bash
git config --global commit.template .gitmessage
```

これにより、`git commit` 実行時に `.gitmessage` の内容が常に表示されます。

以上で準備完了です。次の `git commit` から有効になります。

---

## 🛡 運用ルール（重要）

* Copilot の出力は必ず人間が確認する
* Copilot は下書き生成ツールとして扱う
* フォーマット違反は `.gitmessage` で検知する
* 自動生成をそのまま信用しない

---

## 👥 対象ユーザー

* GitHub Copilot を使用している開発チーム
* コミットメッセージのルールを統一したいチーム
* AI 導入による品質低下を懸念している方
* GitHub 以外の Git ホスティングサービスも併用しているチーム

---

## 🎯 活用シナリオ

* GitHub Copilot によるコミットメッセージの自動生成
* 新メンバー参加時のオンボーディング
* レビュー時の履歴可読性向上
* チーム内ルールの明文化と共有

---

## 💡 Tips：CHANGELOG / リリースノートを Copilot で生成する

コミットメッセージを統一したフォーマットで蓄積しておくと、CHANGELOG やリリースノートの生成にも活用できます。

### CHANGELOG を生成する

**1. 対象範囲のコミットログを取得する**

まず前回タグを確認します。

```bash
# タグ一覧を新しい順に表示
git tag --sort=-version:refname

# 直近のタグ名だけを取得
git describe --tags --abbrev=0
```

取得したタグ名を使ってログを出力します。

```bash
# 直近のタグから現在までのログを1行形式で出力
git log $(git describe --tags --abbrev=0)..HEAD --oneline

# 例：タグがない場合は件数で絞る
git log --oneline -20
```

**2. Copilot Chat に以下のプロンプトを貼り付ける**

```
以下の git log をもとに、CHANGELOG.md を作成してください。

# 形式のルール
- "Keep a Changelog"（https://keepachangelog.com/ja/1.0.0/）の形式に従ってください
- バージョン番号は"セマンティック バージョニング"（https://semver.org/lang/ja/）に従ってください
- バージョン番号は x.y.z とします（実際の番号に置き換えてください）
- 日付は YYYY-MM-DD 形式で記載してください

# セクション分類
- `feat` → Added（新機能）
- `fix`  → Fixed（バグ修正）
- `docs` → Changed（ドキュメント更新）
- `refactor` / `perf` → Changed（変更・改善）
- `chore` / `build` / `ci` → 省略またはChanged

# その他
- 各項目は日本語で簡潔に記述してください
- 絵文字コード（`:sparkles:` など）は出力に含めないでください

--- git log ---
<ここに git log の出力を貼り付け>
```

**3. 出力を確認・編集して `CHANGELOG.md` に反映する**

> ⚠️ Copilot の出力はあくまで下書きです。誤った分類や欠落がないか必ず人間が確認してください。

### リリースノートを生成する

リリースノートは CHANGELOG と異なり、**利用者視点**で重要な変更を前面に出した文書です。  
タグを打つ際のコミットメッセージ（複数行）や、GitHub / GitLab のリリースページへの掲載文として活用できます。

**1. CHANGELOG の該当バージョンの内容を用意する**

前の手順で生成した `CHANGELOG.md` から、リリース対象のバージョンのセクションをコピーします。

**2. Copilot Chat に以下のプロンプトを貼り付ける**

```
以下の CHANGELOG をもとに、リリースノートを作成してください。

# 方針
- 利用者（エンドユーザー・導入チーム）の視点で重要な変更を前面に出してください
- 「新機能」「改善」「バグ修正」を上位に配置してください
- ドキュメント更新・内部実装・CI/ビルド変更などは「その他」としてまとめてください
- 専門的な実装の詳細は省き、変更の恩恵が伝わる表現にしてください
- 各項目は日本語で簡潔に記述してください

# 出力形式
- タグ打ち時のコミットメッセージとして使えるよう、1行目にサマリー、空行を挟んで詳細を記述してください
- バージョン番号： x.y.z（実際の番号に置き換えてください）

--- CHANGELOG ---
<ここに CHANGELOG の該当バージョンの内容を貼り付け>
```

**3. 出力を確認・編集してリリースノートとして利用する**

> ⚠️ Copilot の出力はあくまで下書きです。事実と異なる表現がないか必ず人間が確認してください。

### ポイント

コミットメッセージを `feat: :sparkles: ...` / `fix: :bug: ...` の統一フォーマットで蓄積しておくことで、Copilot がタイプ別に自動分類しやすくなります。  
CHANGELOG はその分類結果をそのまま記録し、リリースノートはそれを利用者向けに読み替える——この2段階の活用が本ガイドのフォーマット統一が活きる場面です。

---

## 📘 関連資料

* Semantic Commit Messages
  [https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
* Gitmoji
  [https://gitmoji.dev/](https://gitmoji.dev/)
* GitHub Copilot Documentation
  [https://docs.github.com/en/copilot](https://docs.github.com/en/copilot)

---

## 📄 ライセンス

MIT License – 詳細は [LICENSE](LICENSE) を参照してください。

本ドキュメントおよび構成は自由に利用・改変・再配布が可能です。
商用プロジェクトでも無償で使用できます。

---

**Let's make every commit message count! 🚀**
