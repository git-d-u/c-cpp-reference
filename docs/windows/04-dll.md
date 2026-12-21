# Windows 4. 悪用されやすい DLL と対策

[← 前: ログの場所と見方](03-logs.md) | [目次](../index.md)

---

> 攻撃に使われやすい DLL、守り方、逆効果になる「やってはいけない対策」を防御する側の視点でまとめています。
> ここに載せた DLL の多くは **Windows に必要な正規のファイル** です。名前が載っていても、ファイル自体が危険という意味ではありません。見るべきなのは、**どこにあるか・誰が読み込んだか・どう呼ばれたか** です。

## 4.1 DLL が悪用される 4 つの型

DLL は、複数のプログラムが共有して使う部品です。読み込まれた DLL は、**読み込んだプログラムと同じ権限** で動きます。

| 型 | 何が起きるか | 本物の DLL は | 主な対策 |
|----|------------|--------------|---------|
| ① 偽物を読み込ませる | 正規の EXE に、同じ名前の偽 DLL を読み込ませる | 無傷 | 置き場所の権限、アプリケーション制御 |
| ② 正規の DLL の機能を使う | `rundll32.exe` などから、正規の DLL の関数を呼ぶ | そのまま使われる | コマンドラインの監視、ASR ルール |
| ③ 読み込み先に登録する | レジストリに DLL を登録し、起動のたびに読み込ませる | 無傷 | 登録先の点検、LSA 保護 |
| ④ メモリ上で書き換える | 読み込み済みの DLL を書き換え、検査を無効にする | ファイルは無傷 | 改ざん防止、EDR など動作の監視 |

①と④では、System32 のファイルを調べても異常は見つかりません。

## 4.2 ① 偽物とすり替えられやすい DLL

### 仕組み：DLL の検索順序

プログラムが DLL を **名前だけ** で指定すると、Windows は決まった順にフォルダを探し、最初に見つけたものを読み込みます。通常のデスクトップアプリでは、主に次の順です（既定の「安全な DLL 検索モード」の場合）。

```
 1. Known DLLs (registered in the registry)
 2. Folder of the EXE            <- fake DLL is placed here
 3. C:\Windows\System32          <- real DLL is here
 4. 16-bit system folder
 5. C:\Windows
 6. Current folder
 7. Folders in PATH
```

- EXE と同じフォルダが System32 より先なので、そこに偽物があると本物より先に読み込まれます。
- **Known DLLs** に登録された DLL（`kernel32.dll`、`user32.dll` など）は、システムのものが使われます。`version.dll` のように、登録されていない DLL が狙われます。
- 上の図は要点だけです。実際には、この前に DLL リダイレクトや、読み込み済みモジュールの確認などがあります。

| 手口 | 内容 |
|------|------|
| DLL サイドローディング | 正規の署名付き EXE を、偽 DLL と一緒に書き込めるフォルダへ置いて起動する |
| 検索順序ハイジャック | 本物より先に検索されるフォルダに偽物を置く |
| ファントム DLL | プログラムが探すのに、実際には存在しない DLL の名前で置く |
| 環境変数の悪用 | 環境変数を変えて、攻撃者のフォルダから読み込ませる |

### 狙われやすい DLL

公開データベース [HijackLibs](https://hijacklibs.net/) に、「すり替えが成立する EXE」の登録が多い DLL です（2026 年 12 月 21 日に集計。全 629 件）。

| DLL | 本来の役割 | 登録されている EXE の数 |
|-----|-----------|----------------------|
| `netutils.dll` | ネットワーク管理 API の補助 | 62 |
| `propsys.dll` | ファイルなどのプロパティの処理 | 60 |
| `sspicli.dll` | 認証（SSPI）の窓口 | 59 |
| `version.dll` | ファイルのバージョン情報の取得 | 42 |
| `iphlpapi.dll` | IP アドレスなどネットワーク情報の取得 | 41 |
| `cryptbase.dll` | 暗号の基本機能 | 37 |
| `userenv.dll` | ユーザープロファイルの処理 | 34 |
| `uxtheme.dll` | 画面のテーマの描画 | 26 |
| `winhttp.dll` | HTTP 通信 | 21 |
| `wtsapi32.dll` | リモートデスクトップのセッション管理 | 19 |

> この数は「すり替えに使える EXE の種類」です。**実際の攻撃の件数や危険度の順位ではありません。**

攻撃での使用が報告されている例です。

| DLL | 報告されている例 |
|-----|----------------|
| `version.dll` | Brute Ratel C4。Microsoft の署名付き `OneDriveUpdater.exe` と同じフォルダに偽物を置いた |
| `wtsapi32.dll` | AshTag。正規の EXE と組み合わせて読み込ませた |
| `mpclient.dll` | LockBit の攻撃。Microsoft Defender のコマンドラインツールに偽物を読み込ませた |
| `libvlc.dll` | VLC メディアプレーヤーの部品。古い VLC と組み合わせて使われた |
| `wlbsctrl.dll` | 通常は存在しない DLL（ファントム DLL）として知られる。Windows 8 以前の IKEEXT サービスが読み込もうとする（HijackLibs の記載） |

## 4.3 ② 機能を悪用されやすい正規の DLL

`rundll32.exe` は、DLL の中の関数を呼び出す Windows 標準のプログラムです。署名付きの正規のファイルだけで動くため、見逃されやすくなります。

| DLL | 悪用される機能 | 目的 | 見つけるポイント |
|-----|--------------|------|----------------|
| `comsvcs.dll` | `MiniDump` | LSASS のメモリを保存し、認証情報を盗む | `rundll32` と `comsvcs` の組み合わせ。見つけたら正規の作業かどうかを必ず確認する |
| `shell32.dll` | `Control_RunDLL`、`ShellExec_RunDLL` | 別の DLL や EXE の起動 | 引数にユーザーフォルダのファイルがある |
| `url.dll`、`ieframe.dll`、`shdocvw.dll` | `OpenURL` | `.url` や `.hta` を経由した起動 | 引数が `.url`、`.hta` |
| `mshtml.dll` | `PrintHTML` など | HTA、スクリプトの実行 | 引数に `.hta`、`javascript:` |
| `advpack.dll`、`ieadvpack.dll`、`setupapi.dll`、`syssetup.dll` | INF ファイルの処理 | INF に書いたスクリプトや EXE の実行 | 引数がユーザーフォルダや共有フォルダの `.inf` |
| `pcwutl.dll`、`zipfldr.dll` | `LaunchApplication`、`RouteTheCall` | EXE の起動の肩代わり | `rundll32` の子プロセスが不自然 |
| `dfshim.dll` | `ShOpenVerbApplication` | ClickOnce アプリの実行 | 引数が知らないサイトの URL |
| `scrobj.dll` | スクリプトレットの実行 | `regsvr32.exe` 経由のスクリプト実行（Squiblydoo） | `regsvr32` の `/i:` に URL がある |

- 関数は名前ではなく **番号（序数）** でも呼べます。関数名だけで探すと見逃します。
- `rundll32` は、コントロールパネルを開くときなど正規の用途でも動きます。引数、親プロセス、通信の有無を合わせて判断します。

`system.management.automation.dll` は PowerShell の本体です。`powershell.exe` を使わなくても、この DLL を読み込めば PowerShell の機能を使えます。**`powershell.exe` だけを禁止しても、PowerShell は止まりません。**

## 4.4 ③ DLL を登録される場所

DLL の名前は攻撃者が自由に付けられるので、**登録場所** を点検します。

| 場所 | 読み込まれるタイミング | 悪用の目的 |
|------|--------------------|----------|
| `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` の `Security Packages` | 起動時に LSASS へ | パスワードの窃取（SSP） |
| 同じキーの `Notification Packages` | パスワードの変更時に呼ばれる | 新しいパスワードの窃取（パスワードフィルター） |
| `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Windows` の `AppInit_DLLs` | `user32.dll` を使うプログラムの起動時 | 多くのプログラムへの侵入。セキュアブートが有効なら、この仕組みは無効（Windows 8 以降） |
| `HKCU\Software\Classes\CLSID\{…}\InprocServer32` | その COM 部品が使われたとき | 常駐（COM ハイジャック）。管理者権限なしで書ける |
| サービスの `Parameters\ServiceDll` | `svchost.exe` のサービス開始時 | サービスとしての常駐 |

## 4.5 ④ メモリ上で書き換えられる DLL

| DLL | 本来の役割 | 狙い |
|-----|-----------|------|
| `amsi.dll` | スクリプトの内容をウイルス対策ソフトに渡す | 検査をすり抜ける |
| `ntdll.dll` | OS の機能を呼ぶ入り口。セキュリティ製品が監視のために処理を差し込む（フック）ことがある | フックを外し、監視を逃れる |

ディスク上のファイルは変わらないので、ハッシュ値や署名の確認では見つかりません。

## 4.6 やるべき対策

### すべての PC で

| 対策 | 効く型 | 内容 |
|------|-------|------|
| 普段は一般ユーザーで使う | ①〜④ | System32、Program Files、`HKLM` を書き換えられにくくする |
| Windows とアプリを更新する | ① | すり替えできる欠陥は、アプリの更新で直ることがある |
| 出どころの分からない ZIP や ISO の EXE を起動しない | ① | EXE が正規の署名付きでも、同じフォルダの DLL が偽物のことがある |
| Microsoft Defender の改ざん防止を有効にする | ④ | リアルタイム保護などを勝手に無効にされるのを防ぐ |
| セキュアブートを有効にする | ③ | `AppInit_DLLs` の仕組みが無効になる |
| LSA 保護を有効にする | ②③ | 保護されていないプロセスから LSASS への読み取りや侵入を防ぐ |

LSA 保護は、「Windows セキュリティ」→「デバイス セキュリティ」→「コア分離の詳細」で確認できます。Windows 11 22H2 以降で **自動的に有効になるのは、新規インストール・組織に参加済み・HVCI に対応** の条件を満たす場合です。個人の PC は自分で確認してください。

### 組織で

| 対策 | 効く型 | 内容 |
|------|-------|------|
| App Control for Business（旧 WDAC） | ①② | 許可したコードだけを動かす。DLL も対象になる |
| AppLocker の DLL 規則 | ① | 使う DLL すべてに許可規則が必要。性能が下がることもある |
| ASR ルール | ② | 「LSASS からの資格情報の盗み出しをブロックする」など。Defender のイベント ID **1121** に記録される |
| Credential Guard | ②③ | 認証情報を隔離する。すべての窃取を防げるわけではない |
| Sysmon | ①② | イベント ID **7**（DLL の読み込み）、**10**（他プロセスへのアクセス）を記録する |

> Sysmon のイベント ID 7 は既定で無効です。すべて記録すると膨大な量になるので、ユーザーフォルダからの読み込みなどに絞ります。

### プログラムを作るとき（C / C++）

```c
#include <windows.h>

int main(void)
{
    // このプロセスが後から読み込む DLL の検索先を System32 だけにする
    if (!SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_SYSTEM32))
        return 1;

    // NG: 名前だけの指定。EXE と同じフォルダの偽物を読み込む可能性がある
    // HMODULE h = LoadLibraryW(L"version.dll");

    // OK: 検索先を System32 に限定する
    HMODULE h = LoadLibraryExW(L"version.dll", NULL, LOAD_LIBRARY_SEARCH_SYSTEM32);
    if (h == NULL)
        return 1;

    FreeLibrary(h);
    return 0;
}
```

- 自分のアプリの DLL は、完全なパスで指定します。
- ビルド時にリンクした DLL は `main` より前に読み込まれるので、上のコードでは守れません。MSVC のリンカーオプション `/DEPENDENTLOADFLAG:0x800`（System32 だけを検索）を検討します。EXE と同じフォルダに自作の DLL を置くアプリでは、読み込めなくなるので注意してください。
- インストール先は、一般ユーザーが書き込めないフォルダ（`Program Files` など）にします。

## 4.7 やってはいけない対策

!!! danger "System32 の DLL を削除・改名・置き換えしない"
    `version.dll` や `comsvcs.dll` は Windows やアプリが使う部品です。消すと、アプリや Windows が動かなくなるおそれがあります。
    しかも、①は **別の場所の偽物** を使う手口なので、本物を消しても防げません。

| やってはいけないこと | なぜか | 代わりにすること |
|-------------------|-------|----------------|
| DLL 配布サイトから DLL を入手する | 改ざんされていても気付きにくく、自分で偽物を置くことになりかねない | `DISM` と `sfc` で修復する。アプリの DLL はアプリを再インストールする |
| DLL の **名前だけ** で遮断・削除する | 本物まで止まる。名前を変えれば避けられる | 場所、署名、ハッシュ値で判断する |
| `rundll32.exe` や `regsvr32.exe` を検証なしで全面禁止する | Windows やインストーラーの正規の動作が止まることがある | 監査モードで影響を調べ、怪しい引数や親プロセスに絞る |
| 「署名付きの EXE だから安全」と判断する | サイドローディングは署名付きの EXE を使う | 一緒に置かれた DLL の場所と署名も確認する |
| Defender の除外に `.dll`、`C:\Users`、`Temp` を入れる | 偽物の置き場所が検査されなくなる。Microsoft も除外しないよう明記している | 誤検知はファイルを特定し、完全なパスで最小限に除外する |
| 動かない DLL のために LSA 保護やセキュアブートを切る | 認証情報の窃取や `AppInit_DLLs` の悪用に弱くなる | 対応版に更新する |
| `SafeDllSearchMode` を `0` にする | カレントフォルダが System32 より先に検索される | 既定のまま使う（値が無ければ有効） |
| PATH のフォルダに `Users` の書き込みを許可する | 偽 DLL を置かれ、権限の高いプログラムに読み込まれる | 管理者だけが書き込めるようにする |
| App Control や AppLocker をいきなり強制モードで配る | 必要なアプリや Windows の部品が止まる | 監査モードで記録を集めてから強制する |
| 怪しい DLL を見つけてすぐ消す | 証拠が失われ、侵入の経路や範囲が分からなくなる | ネットワークから切り離し、ハッシュ値と場所を記録する（[証拠の集め方](../forensics/01-basics.md)） |

### 壊れた・足りないシステムの DLL を直す

管理者のコマンドプロンプトで、**この順** に実行します。

```bat
DISM.exe /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

`VCRUNTIME140.dll` などが足りないときは、Microsoft の公式サイトから Visual C++ 再頒布可能パッケージを入れます。

## 4.8 確認のしかた

ここのコマンドは **見るだけ** で、設定は変えません。すべてのプロセスを見るには、管理者の PowerShell で実行します。

### ユーザーが書き込める場所から読み込まれた DLL

```powershell
Get-Process | ForEach-Object { try { $_.Modules } catch {} } |
    Where-Object FileName -match '\\(AppData|ProgramData|Temp|Downloads|Public)\\.*\.dll$' |
    Sort-Object FileName -Unique |
    ForEach-Object {
        $s = Get-AuthenticodeSignature -LiteralPath $_.FileName
        [pscustomobject]@{ Status = $s.Status; Signer = $s.SignerCertificate.Subject; Path = $_.FileName }
    } | Sort-Object Status | Format-List
```

- 正規のアプリも `AppData` や `ProgramData` に DLL を置くので、**表示されただけでは異常ではありません**。
- `Status` が `Valid` 以外で、アプリに心当たりがないものから調べます。

### System32 にあるはずの DLL が別の場所に無いか

```powershell
$names = 'version.dll','cryptbase.dll','userenv.dll','winhttp.dll','propsys.dll','wtsapi32.dll'
Get-ChildItem $env:USERPROFILE, $env:ProgramData -Recurse -Force -File -Filter *.dll -ErrorAction SilentlyContinue |
    Where-Object Name -in $names |
    Select-Object FullName, Length, CreationTime
```

### 登録場所と保護の状態

```powershell
# LSA に登録された DLL と、LSA 保護（RunAsPPL が 1 または 2 なら有効の設定）
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' |
    Select-Object 'Security Packages', 'Notification Packages', RunAsPPL | Format-List

# AppInit_DLLs（通常は空で、LoadAppInit_DLLs は 0）
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows NT\CurrentVersion\Windows' |
    Select-Object AppInit_DLLs, LoadAppInit_DLLs

# ユーザー単位で登録された COM の DLL
Get-ChildItem 'HKCU:\Software\Classes\CLSID' -ErrorAction SilentlyContinue | ForEach-Object {
    $k = Join-Path $_.PSPath 'InprocServer32'
    if (Test-Path $k) { [pscustomobject]@{ CLSID = $_.PSChildName; Dll = (Get-Item $k).GetValue('') } }
}

# セキュアブートと Defender の改ざん防止（True なら有効。1 行目は管理者で実行）
Confirm-SecureBootUEFI
(Get-MpComputerStatus).IsTamperProtected
```

- `Notification Packages` の `scecli` は Windows 標準です。見覚えのない名前があれば調べます。
- 登録場所は、[2章](02-security.md) の **Autoruns** でもまとめて確認できます。

### rundll32 / regsvr32 の実行の記録

プロセスの作成（イベント ID 4688）とコマンドラインの記録を有効にしている場合に使えます（[3章](03-logs.md)）。

```powershell
Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4688; StartTime=(Get-Date).AddDays(-1) } |
    Where-Object Message -match 'rundll32\.exe|regsvr32\.exe' |
    Select-Object TimeCreated, Message | Format-List
```

## 参考資料

- [Dynamic-link library search order (Microsoft Learn)](https://learn.microsoft.com/ja-jp/windows/win32/dlls/dynamic-link-library-search-order) / [Dynamic-Link Library Security](https://learn.microsoft.com/ja-jp/windows/win32/dlls/dynamic-link-library-security)
- [/DEPENDENTLOADFLAG (Microsoft Learn)](https://learn.microsoft.com/ja-jp/cpp/build/reference/dependentloadflag)
- [Configure added LSA protection (Microsoft Learn)](https://learn.microsoft.com/ja-jp/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection)
- [AppInit DLLs and Secure Boot (Microsoft Learn)](https://learn.microsoft.com/ja-jp/windows/win32/dlls/secure-boot-and-appinit-dlls)
- [Attack surface reduction rules reference (Microsoft Learn)](https://learn.microsoft.com/ja-jp/defender-endpoint/attack-surface-reduction-rules-reference)
- [Defender の除外でよくある間違い (Microsoft Learn)](https://learn.microsoft.com/ja-jp/defender-endpoint/common-exclusion-mistakes-microsoft-defender-antivirus)
- [App Control を回避できるアプリの一覧 (Microsoft Learn)](https://learn.microsoft.com/ja-jp/windows/security/application-security/application-control/app-control-for-business/design/applications-that-can-bypass-appcontrol) / [AppLocker の DLL 規則](https://learn.microsoft.com/ja-jp/windows/security/application-security/application-control/app-control-for-business/applocker/dll-rules-in-applocker)
- [Sysmon (Sysinternals)](https://learn.microsoft.com/ja-jp/sysinternals/downloads/sysmon)
- [システムファイルチェッカーと DISM (Microsoft サポート)](https://support.microsoft.com/help/929833)
- MITRE ATT&CK: [T1574.001 DLL のハイジャック](https://attack.mitre.org/techniques/T1574/001/) / [T1218.011 Rundll32](https://attack.mitre.org/techniques/T1218/011/) / [T1218.010 Regsvr32](https://attack.mitre.org/techniques/T1218/010/) / [T1003.001 LSASS Memory](https://attack.mitre.org/techniques/T1003/001/) / [T1547.005 SSP](https://attack.mitre.org/techniques/T1547/005/) / [T1556.002 Password Filter DLL](https://attack.mitre.org/techniques/T1556/002/) / [T1546.015 COM Hijacking](https://attack.mitre.org/techniques/T1546/015/) / [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/)
- [HijackLibs](https://hijacklibs.net/) — すり替えられる DLL のデータベース / [LOLBAS](https://lolbas-project.github.io/) — 悪用される正規のプログラムと DLL の一覧

---

[← 前: ログの場所と見方](03-logs.md) | [目次](../index.md)
