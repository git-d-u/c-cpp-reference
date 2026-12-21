# Git 2. 困ったときのリファレンス

[← 前: 基本の知識と操作](01-basics.md) | [目次](../index.md) | [次: 管理方法の注意点 →](03-management.md)

---

> エラー文は Git 2.56（Windows、英語表示）のものです。ページ内検索で、表示されたエラー文の一部を探してください。

## 2.1 まず確認すること

```bash
git status            # 今の状態。次に何をすればよいかも表示される
git branch -vv        # 今いるブランチと、対応するリモートのブランチ
git remote -v         # 送り先の URL
git log --oneline -5  # 最近の commit
```

!!! danger "焦って打たない 3 つのコマンド"
    | コマンド | 失うもの |
    |---------|---------|
    | `git reset --hard` | commit していない変更（元に戻せない） |
    | `git clean -fd` | Git が管理していないファイル（元に戻せない） |
    | `git push --force` | リモートにある他の人の commit |

    迷ったら、先に **フォルダごとコピー** しておけば、必ずやり直せます。

## 2.2 commit できない

| 表示 | 原因 | 直し方 |
|------|------|-------|
| `Author identity unknown`<br>`Please tell me who you are` | 名前とメールが未設定 | [1.2](01-basics.md#12-最初の設定) の設定をする |
| `no changes added to commit` | 変更を add していない | `git add <ファイル>` |
| `Untracked files:` だけが出る | 新しいファイルを add していない | `git add <ファイル>` |
| `nothing to commit, working tree clean` | 変更が無い、または commit 済み | 保存し忘れ、別のフォルダでの作業、`.gitignore` を確認する |
| `pathspec '…' did not match any files` | ファイル名か場所が違う | `git status` に出る名前で指定する |
| `The following paths are ignored` | `.gitignore` の対象 | `git check-ignore -v <ファイル>` で、どの行が原因か分かる |
| `Committing is not possible because you have unmerged files` | コンフリクトが残っている | [2.5](#25-コンフリクト競合したとき) |
| `Unable to create '….git/index.lock': File exists` | 別の Git が動作中、または異常終了の残り | エディタなどの Git を終了する。**何も動いていないと確認できたら** `index.lock` を消す |
| `not a git repository` | Git の管理外のフォルダにいる | `cd` で移動する。新しく始めるなら `git init` |
| `detected dubious ownership` | フォルダの所有者が別のユーザー（Windows の再インストール後など） | 自分のフォルダなら所有者を直すか、`git config --global --add safe.directory <パス>` |
| `Filename too long` | Windows のパスの長さの制限 | 浅いフォルダに置く、または `git config --global core.longpaths true` |
| 自分が書いた覚えのないメッセージで止まる | commit 前の検査（フック）で不合格 | 表示された問題を直す。`--no-verify` で飛ばさない |

- **空のフォルダ** は Git に記録できません。残したいときは、中に `.gitkeep` などの空ファイルを置きます。
- commit のあとに変な画面から戻れないときは、メッセージの入力画面（Vim）です。`Esc` を押し、`:wq` で保存して終了、`:q!` で中止します。`-m "説明"` を付ければ、この画面は出ません。

## 2.3 push できない

### 送り先・ブランチの問題

| 表示 | 原因 | 直し方 |
|------|------|-------|
| `No configured push destination` | リモートが未登録 | `git remote add origin <URL>` |
| `remote origin already exists` | 登録済み | URL を変えるなら `git remote set-url origin <URL>` |
| `The current branch … has no upstream branch` | 対応するリモートのブランチが未設定 | `git push -u origin <ブランチ>` |
| `src refspec main does not match any` | そのブランチが無い、または **commit が 1 つも無い** | `git branch` で名前を確認する（`master` かもしれない）。無ければ先に commit する |
| `Everything up-to-date` なのに反映されない | commit していない、または別のブランチにいる | `git status` と `git branch -vv` |

### リモートのほうが進んでいる

```
 ! [rejected]        main -> main (fetch first)
 ! [rejected]        main -> main (non-fast-forward)
```

リモートに、手元に無い commit があります。**`--force` ではなく、先に取り込みます。**

```bash
git pull --rebase       # 自分の commit をリモートの最新の上に載せ直す
git push
```

- `git pull` で `Need to specify how to reconcile divergent branches` と出たら、方法が決まっていません。`git pull --rebase`（一直線にする）か `git pull --no-rebase`（合流させる）を指定します。
- `refusing to merge unrelated histories` は、GitHub 側で README を作ったあと、手元の別の履歴とつなげようとしたときなどに出ます。同じプロジェクトだと確認できたら、`git pull origin main --no-rebase --allow-unrelated-histories` で合流できます。

### ログイン・権限の問題（GitHub）

| 表示 | 原因 | 直し方 |
|------|------|-------|
| `Support for password authentication was removed` | GitHub のパスワードを入力した（2021 年 8 月 13 日に廃止） | ブラウザでログインする（Git Credential Manager）か、個人用アクセストークンか SSH を使う |
| `Authentication failed` | 保存された認証情報が古い、期限切れ | Windows の「資格情報マネージャー」→「Windows 資格情報」で `git:https://github.com` を消し、もう一度 push してログインする |
| `403`、`Permission … denied to …` | 別のアカウントでログインしている、書き込み権限が無い | 表示されたユーザー名を確認する。違うなら上と同じ手順で入れ直す |
| `Repository not found` | URL の間違い、または **非公開で権限が無い** | `git remote -v` の URL と、ログイン中のアカウントを確認する |
| `Permission denied (publickey)` | SSH 鍵が未登録、使われていない | `ssh -T git@github.com` で確認する。公開鍵を GitHub に登録する |
| `Could not resolve host` | ネットワークにつながっていない | 接続、VPN、プロキシを確認する |

### GitHub に拒否される

| 表示 | 原因 | 直し方 |
|------|------|-------|
| `GH001: Large files detected` | 100 MiB を超えるファイルがある（50 MiB を超えると警告） | commit から取り除く。必要なら Git LFS を使う |
| `GH006: Protected branch update failed` | 保護されたブランチへ直接 push した | 別のブランチに push し、プルリクエストを作る |
| `GH013: Repository rule violations found` | リポジトリのルール違反。`Push cannot contain secrets` とあれば、秘密の情報を検出 | 表示された commit から秘密を取り除く（下） |
| メールアドレスの公開を理由に拒否される | 非公開にしたメールアドレスが commit に入っている | noreply アドレスを設定し、`git commit --amend --reset-author --no-edit` で作り直す（最新の commit だけの場合） |

大きなファイルや秘密は、**消して新しく commit しても直りません**。前の commit に残っているためです。最新の commit で入れた場合は、次のように作り直します。

```bash
git rm --cached <ファイル>           # 手元のファイルは残し、Git の管理から外す
echo "<ファイル>" >> .gitignore
git add .gitignore
git commit --amend --no-edit        # 直前の commit を作り直す
git push
```

もっと前の commit に入っているときは、[3.4](03-management.md#34-秘密の情報を上げてしまったら) を参照してください。

## 2.4 取り消したい

| したいこと | コマンド | push 済みでも安全か |
|-----------|---------|-------------------|
| 編集を捨て、最後の commit の状態に戻す | `git restore <ファイル>`（変更は**消える**） | — |
| add を取り消す（変更は残る） | `git restore --staged <ファイル>` | — |
| 直前の commit のメッセージや入れ忘れを直す | `git add <ファイル>` → `git commit --amend` | ✕ |
| 直前の commit を取り消す（変更は残る） | `git reset --soft HEAD~1` | ✕ |
| 直前の commit を変更ごと捨てる | `git reset --hard HEAD~1` | ✕ |
| **push 済みの commit を打ち消す** | `git revert <ID>` | **○** |

`revert` は「逆の変更」を新しい commit として足すので、他の人の履歴を壊しません。✕ のものは履歴を書き換えるため、push する前だけにします。

## 2.5 コンフリクト（競合）したとき

同じ場所を別々に変更すると、Git はどちらを使うか決められず、ファイルに印を付けて止まります。

```
<<<<<<< HEAD
自分の側の内容
=======
相手の側の内容
>>>>>>> 30645ea
```

1. `git status` で `both modified` のファイルを確認します。
2. ファイルを開き、正しい内容に直して、`<<<<<<<`、`=======`、`>>>>>>>` の行を **すべて消します**。
3. `git add <ファイル>` で、解決したことを伝えます。
4. merge の途中なら `git commit`、rebase の途中なら `git rebase --continue` で続けます。

**やめて元に戻す** なら、`git merge --abort` または `git rebase --abort` です。どちらの途中かは `git status` に出ます。

!!! note "rebase 中は左右が逆になる"
    rebase は「リモートの最新の上に、自分の commit を載せ直す」作業です。そのため `HEAD` 側が **リモートの内容**、下側が **自分の内容** になります。

## 2.6 消してしまったものを取り戻す

commit したものは、ほとんど取り戻せます。`git reflog` に、`HEAD` が動いた記録が残っています。

```bash
git reflog
# 7196142 HEAD@{0}: reset: moving to HEAD~2      <- 間違えて戻した
# 8ab4cb5 HEAD@{1}: revert: Revert "c2b"         <- この状態に戻りたい

git branch rescue 8ab4cb5      # その時点に名前を付ける（安全。まずこれをする）
```

| 状況 | 直し方 |
|------|-------|
| `reset --hard` で commit を消した | 上の手順。中身を確かめてから `git merge rescue` などで戻す |
| ブランチを消した | 消したときに表示された ID で `git branch <名前> <ID>` |
| `main` に commit したが、別のブランチのつもりだった（push 前） | `git branch feature` で今の位置に名前を付け、`git reset --hard HEAD~1` で `main` を戻す（**未 commit の変更が無いことを確認してから**） |
| `you are leaving 1 commit behind` と出た | 表示された ID で `git branch <名前> <ID>`。ブランチの外（detached HEAD）で commit していた |
| 消したファイルを戻す | `git restore <ファイル>`。前の版なら `git restore --source=<ID> <ファイル>` |
| `would be overwritten by checkout` でブランチを移動できない | commit するか、`git stash` でしまってから移動する |

- reflog は **自分の PC だけ** の記録です。初期設定では 90 日（どこからもたどれない commit は 30 日）で期限が切れます。
- **一度も add も commit もしていない変更は、Git では戻せません。** エディタの履歴（VS Code の「タイムライン」など）を確認します。

## 参考資料

- [git-push](https://git-scm.com/docs/git-push) / [git-reflog](https://git-scm.com/docs/git-reflog) / [git-config](https://git-scm.com/docs/git-config)
- [GitHub 上の大きなファイル (GitHub Docs)](https://docs.github.com/ja/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [Error: Permission denied (publickey) (GitHub Docs)](https://docs.github.com/ja/authentication/troubleshooting-ssh/error-permission-denied-publickey)
- [パスワード認証の廃止 (GitHub Blog)](https://github.blog/changelog/2021-08-12-git-password-authentication-is-shutting-down/)
- [コマンドラインでのプッシュ保護 (GitHub Docs)](https://docs.github.com/ja/code-security/how-tos/secure-your-secrets/work-with-leak-prevention/push-protection-on-the-command-line)
- [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager)

---

[← 前: 基本の知識と操作](01-basics.md) | [目次](../index.md) | [次: 管理方法の注意点 →](03-management.md)
