# Git 3. 管理方法の注意点

[← 前: 困ったときのリファレンス](02-troubleshooting.md) | [目次](../index.md)

---

## 3.1 上げてはいけないもの

| 種類 | 例 |
|------|----|
| 認証情報 | パスワード、API キー、トークン、`.env`、秘密鍵（`id_ed25519`、`*.pem`、`*.pfx`） |
| 個人情報・社内情報 | 氏名や連絡先の入ったデータ、DB のダンプ、ログ、社内のサーバー名 |
| 自動で作られるもの | `node_modules/`、`__pycache__/`、`*.obj`、`*.exe`、`build/` |
| 大きなファイル | 動画、ディスクイメージ。GitHub は 100 MiB を超えるファイルを拒否する |
| 自分の環境だけのもの | ローカルのパスが入った設定、OS の `Thumbs.db`、`.DS_Store` |

> **非公開リポジトリでも、秘密は入れません。** 権限のある全員に見え、あとで公開に変えたときや、アカウントが乗っ取られたときに漏れます。

コードには値を書かず、環境変数などから読み込みます。リポジトリには、値を空にした見本（`.env.example`）だけを入れます。

## 3.2 .gitignore

```gitignore
# 秘密の情報
.env
*.pem
*.pfx

# 自動で作られるもの
build/
*.log

# 除外の中から、これだけは入れる
!.env.example
```

- **最初の commit の前** に作ります。言語ごとのひな型が [github/gitignore](https://github.com/github/gitignore) にあります。
- `.gitignore` は **まだ管理していないファイル** にだけ効きます。すでに commit したファイルは、書き足しても記録され続けます。

```bash
git rm --cached .env          # 手元のファイルは残し、管理から外す
git commit -m "設定ファイルを管理対象から外す"
```

!!! warning "管理から外しても、過去の commit には残る"
    秘密の情報だった場合は、これだけでは足りません。[3.4](#34-秘密の情報を上げてしまったら) に進んでください。

## 3.3 commit と push の前の確認

```bash
git status                        # 余計なファイルが無いか
git diff --staged                 # commit される中身
git log --oneline "@{u}.."        # push される commit
git log --format="%an <%ae>" -3   # commit に入る名前とメールアドレス
git push --dry-run                # 送らずに、送り先と範囲だけ確認する
```

- `git add .` は便利ですが、余計なファイルも入ります。直後に必ず `git status` を見ます。
- commit は 1 つの目的ごとに小さく分けます。原因を探すときや、取り消すときに楽になります。
- メッセージには「何を、なぜ変えたか」を書きます。公開する場合は、メッセージ自体も誰でも読めることに注意します。

## 3.4 秘密の情報を上げてしまったら

!!! danger "最初にするのは、履歴の削除ではなく「無効化」"
    公開された秘密は、すでに誰かに取得されたものとして扱います。履歴を消しても、取得済みのコピーは消せません。

1. **無効にして作り直します。** パスワード、API キー、トークンを、発行元で無効にします。
2. **悪用されていないか確認します。** 発行元のサービスの利用履歴やログを見ます。
3. **コードから値を取り除きます。** 環境変数などに置き換えます。
4. **必要な場合だけ、履歴から消します。** GitHub は、無効化できた秘密なら、通常は履歴の書き換えは不要としています。個人情報のように **無効化できないもの** は、[git-filter-repo](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) で書き換えます。

履歴を書き換えても、次の場所には残ることがあります。

- 他の人の clone や fork
- commit の ID を直接指定したときの、GitHub の表示（キャッシュ）。削除は GitHub のサポートに依頼します。

書き換える前の clone から誰かが push すると、秘密が **もう一度入ってしまいます**。関係者に clone し直してもらいます。

## 3.5 強制 push の注意

`--force` は、リモートの履歴を手元の履歴で **置き換えます**。他の人の commit があれば消えます。

| やり方 | 動き |
|-------|------|
| `git push --force` | 相手の状態を確かめずに上書きする。**使わない** |
| `git push --force-with-lease` | 最後に見たときからリモートが変わっていれば、`(stale info)` と表示して止まる |
| `git push --force-with-lease=main:<ID> origin main` | リモートの `main` が指定した ID のときだけ上書きする。一番確実 |

- `--force-with-lease` だけでは、直前に `git fetch` すると「見た」ことになり、守りが効きません。エディタが自動で fetch する場合もあるので、`git log origin/main` で中身を確認してから使います。
- 共有のブランチ（`main` など）では、強制 push をしません。**自分だけが使うブランチ** に限ります。
- 間違えて上書きしたら、上書き前の commit を持っている PC で `git reflog` を探します。

## 3.6 アカウントとリポジトリを守る

| 項目 | 内容 |
|------|------|
| 二要素認証 | 有効にし、リカバリーコードを **PC の外** にも保管する |
| トークン | 対象のリポジトリと権限を絞れる **fine-grained** を選び、有効期限を付ける |
| トークンの置き場所 | リモートの URL やスクリプトに書かない。Git Credential Manager に任せる |
| `main` の保護 | ブランチ保護を設定する。強制 push と削除を防げる |
| プッシュ保護 | 秘密を含む push を GitHub が止める。**安易に回避しない** |
| 公開と非公開 | 公開に変える前に、**過去の履歴も含めて** 秘密が無いか確認する |

```bash
# URL にトークンやパスワードが入っていないか確認する
git remote -v
```

## 3.7 バックアップ

- push していない commit は、**その PC にしかありません**。PC が壊れると失われます。
- 逆に GitHub だけに頼ると、アカウントに入れなくなったときに困ります。大事なものは別の場所にも残します。

```bash
# 全ブランチの履歴を 1 つのファイルにまとめる
git bundle create backup.bundle --all
git bundle verify backup.bundle

# 復元する
git clone backup.bundle restored
```

`git bundle` に入るのは **commit したものだけ** です。未 commit の変更、stash、`.gitignore` で除外したファイル（`.env` など）は、別に控えます。

!!! warning "OneDrive などの同期フォルダに置かない"
    クラウドの同期サービスでリポジトリを同期すると、履歴の一部が欠けるなど、壊れることがあります（[Git 公式の FAQ](https://git-scm.com/docs/gitfaq) も使わないよう注意しています）。別の PC と共有するときは push と pull を使います。

## 3.8 やってはいけないこと

| やってはいけないこと | なぜか | 代わりにすること |
|-------------------|-------|----------------|
| push を拒否されたら `--force` する | 他の人の commit が消える | `git pull --rebase` で取り込んでから push する |
| 共有済みの commit を `amend`・`rebase`・`reset` する | 他の人の履歴と食い違う | `git revert` で打ち消す |
| 秘密を消した commit を足して済ませる | 過去の commit から読める | まず無効化する |
| `.git` フォルダを手で編集・削除する | 履歴がすべて失われることがある | Git のコマンドを使う |
| `safe.directory` に `*` を指定する | 所有者の検査がすべて無効になる | 必要なフォルダだけを指定する |
| `--no-verify` で検査を飛ばす | 秘密の検出などもすり抜ける | 指摘された問題を直す |
| 知らない人のリポジトリを、確かめずにビルド・実行する | ビルドスクリプトなどが自分の権限で動く | 中身を読み、隔離した環境で試す |

## 参考資料

- [リポジトリからの機微なデータの削除 (GitHub Docs)](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [個人用アクセストークンの管理 (GitHub Docs)](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [保護されたブランチについて (GitHub Docs)](https://docs.github.com/ja/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [gitignore](https://git-scm.com/docs/gitignore) / [git-push](https://git-scm.com/docs/git-push)（`--force-with-lease` の注意） / [git-config](https://git-scm.com/docs/git-config)（`safe.directory`）

---

[← 前: 困ったときのリファレンス](02-troubleshooting.md) | [目次](../index.md)
