# Git 1. 基本の知識と操作

[目次](../index.md) | [次: 困ったときのリファレンス →](02-troubleshooting.md)

---

> **Git** はファイルの変更履歴を記録する道具、**GitHub** は Git の履歴を置いて共有するサービスです。Git だけなら、インターネットもアカウントも要りません。

## 1.1 仕組み：変更は 4 つの場所を移動する

```
 working tree  -- git add -->  staging area  -- git commit -->  local repo  -- git push -->  remote
 (your files)                  (next commit)                    (.git)                       (GitHub)
      ^                                                             |                            |
      |                                                             |<-------- git fetch --------|
      |<---------------------------- git pull (fetch + merge) ----------------------------------|
```

| 場所 | 説明 |
|------|------|
| 作業ツリー（working tree） | 普段編集しているファイル |
| ステージ（staging area） | 次の commit に入れる変更を選んで置く場所 |
| ローカルリポジトリ | 自分の PC の `.git` フォルダ。commit はここに記録される |
| リモートリポジトリ | GitHub など。push して初めて他の人に見える |

**commit しただけでは GitHub に上がりません。** 逆に、push するまでは手元だけの話なので、安全にやり直せます。

| 用語 | 意味 |
|------|------|
| commit | ある時点の記録。`7620d25` のような ID（ハッシュ）が付く |
| ブランチ | 作業の流れの名前。最新の commit を指す |
| `HEAD` | 今いる場所。`HEAD~1` は 1 つ前の commit |
| `origin` | リモートに付ける名前。clone すると自動でこの名前になる |
| `origin/main` | 最後に通信したときの、リモートの `main` の位置 |

## 1.2 最初の設定

```bash
git config --global user.name "<user>"
git config --global user.email "<ID>+<user>@users.noreply.github.com"
git config --global init.defaultBranch main

git config --list --show-origin     # 今の設定と、書かれているファイルを確認
```

!!! warning "メールアドレスは commit に残り、公開すると誰でも見られる"
    GitHub に公開するなら、GitHub が用意する **noreply アドレス** を使います。自分のアドレスは、GitHub の「Settings」→「Emails」で確認できます。

`--global` を付けると PC 全体（自分のユーザー）の設定、付けないとそのリポジトリだけの設定になります。

## 1.3 リポジトリを用意する

```bash
# A. GitHub にあるものを手元に持ってくる
git clone https://github.com/<user>/<repo>.git

# B. 手元のフォルダを新しく管理し、GitHub の空のリポジトリに上げる
git init
git add .
git status                          # 余計なファイルが無いか確認する
git commit -m "最初のコミット"
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main             # -u は初回だけ。以後は git push で済む
```

> B では、GitHub 側で README などを作らず **空のまま** にしておくと、履歴の食い違いが起きません。

## 1.4 毎日の流れ

```bash
git pull                    # 1. 最新にする
# （ファイルを編集する）
git status                  # 2. 何が変わったか
git diff                    # 3. 変更の中身
git add <ファイル>           # 4. commit に入れるものを選ぶ
git diff --staged           # 5. commit される中身を最後に確認
git commit -m "説明"         # 6. 記録する
git push                    # 7. GitHub に上げる
```

`git status -s` の記号の読み方です。左の列がステージ、右の列が作業ツリーです。

| 表示 | 意味 |
|------|------|
| `??` | Git がまだ管理していない新しいファイル |
| ` M`（右） | 変更したが、add していない |
| `M `（左） | 変更を add 済み |
| `A ` | 新しいファイルを add 済み |
| `D ` | 削除を add 済み |
| `UU` | コンフリクト（競合）している |

## 1.5 履歴と差分を見る

| コマンド | 内容 |
|---------|------|
| `git log --oneline --graph --all` | 全ブランチの履歴を 1 行ずつ、図で表示 |
| `git show <ID>` | その commit の変更内容 |
| `git log -p <ファイル>` | ファイルの変更の移り変わり |
| `git blame <ファイル>` | 各行を最後に変えた commit |
| `git log --oneline "@{u}.."` | まだ push していない commit |
| `git diff main feature` | 2 つのブランチの差 |

> `@{u}` や `HEAD@{1}` は、PowerShell では **必ず引用符で囲みます**。`@{ }` が PowerShell の文法と重なるためです。

## 1.6 ブランチ

```bash
git switch -c feature       # 作って移動する
git switch main             # 移動する
git branch                  # 一覧（* が今いるブランチ）

git switch main             # main に取り込む
git merge feature
git branch -d feature       # 取り込み済みのブランチを消す
git push -u origin feature  # ブランチを GitHub に上げる
```

`git checkout` は、ブランチの移動とファイルの復元の両方を行う古くからのコマンドです。今は、移動は `git switch`、復元は `git restore` に分かれています。

| まとめ方 | 特徴 | 使いどころ |
|---------|------|----------|
| `merge` | 履歴をそのまま残し、合流を記録する | 迷ったらこちら |
| `rebase` | 自分の commit を最新の上に作り直し、一直線にする（ID が変わる） | **まだ push していない** 自分だけの commit |

## 1.7 作業を一時的に片付ける（stash）

```bash
git stash -u                # 変更をしまう（-u は新しいファイルも含める）
git stash list
git stash pop               # 取り出す
```

`pop` でコンフリクトが起きたときは、stash は消えずに残ります。直したあとに `git stash drop` で消します。

## 参考資料

- [Pro Git（日本語版）](https://git-scm.com/book/ja/v2)
- [メールアドレスのリファレンス (GitHub Docs)](https://docs.github.com/ja/account-and-profile/reference/email-addresses-reference)

---

[目次](../index.md) | [次: 困ったときのリファレンス →](02-troubleshooting.md)
