# C言語 11. 標準ライブラリ関数一覧とヘッダ

[← 前: OS コマンドの呼び出しと疑似コマンドの作成](10-os-commands.md) | [目次](../index.md) | [次: 標準関数の使用例（入出力・文字列・文字） →](12-stdlib-io-string.md)

---

標準ライブラリの関数と、使うために必要なヘッダの一覧です。**リンクになっている関数名を押すと、書式・戻り値・使用例に移動します。**
`<stdio.h>`・`<string.h>`・`<ctype.h>` 以外の使用例は準備中です。
C11/C17 を基準にしています。C23 で加わったものは [11.8](#118-c23-で加わった主なもの) にまとめました。

## 11.1 ヘッダの読み込み方

標準ライブラリの関数を使うには、ファイルの先頭で、その関数の宣言が入ったヘッダを `#include` で読み込みます。

```c
#include <stdio.h>     /* printf を使うため */
#include <string.h>    /* strlen を使うため */

int main(void)
{
    printf("%zu\n", strlen("hello"));   // => 5
    return 0;
}
```

| 症状 | 原因と直し方 |
|------|--------------|
| `implicit declaration of function 'xxx'` | ヘッダを読み込んでいない。下の一覧で探して `#include` を書く |
| `undefined reference to 'sqrt'` | Linux で数学関数の本体がつながっていない。コンパイルの命令の最後に `-lm` を付ける |
| `C4996: 'strcpy': This function or variable may be unsafe` | Visual C++ の警告。安全な関数に替えるのが基本。`_CRT_SECURE_NO_WARNINGS` を定義すると警告は消えるが、危険な点は残る |

- 標準のヘッダは、どの順番で読み込んでもよい。同じヘッダを2回読み込んでも問題ない（`<assert.h>` だけは、読み込むたびに `NDEBUG` の有無で動作が変わる）。
- 他のヘッダが間接的に読み込んでくれることを当てにせず、使う関数のヘッダは自分で書く。

## 11.2 標準ヘッダ一覧（C17 の 29 個）

| ヘッダ | 使えるようになるもの | 規格 |
|--------|----------------------|------|
| `<assert.h>` | 条件の確認（`assert`） | C89 |
| `<complex.h>` | 複素数 | C99 |
| `<ctype.h>` | 文字の種類を調べる・変える | C89 |
| `<errno.h>` | エラー番号 `errno` | C89 |
| `<fenv.h>` | 小数の丸め方と例外の設定 | C99 |
| `<float.h>` | 小数の型の範囲（`DBL_MAX` など。関数はない） | C89 |
| `<inttypes.h>` | `int64_t` などの表示用マクロと変換 | C99 |
| `<iso646.h>` | `and`・`or` などの別の書き方（関数はない） | C95 |
| `<limits.h>` | 整数型の範囲（`INT_MAX` など。関数はない） | C89 |
| `<locale.h>` | 地域の設定 | C89 |
| `<math.h>` | 数学関数 | C89 |
| `<setjmp.h>` | 関数をまたいで戻る | C89 |
| `<signal.h>` | シグナル（Ctrl+C など） | C89 |
| `<stdalign.h>` | `alignas`・`alignof`（関数はない） | C11 |
| `<stdarg.h>` | 可変長引数 | C89 |
| `<stdatomic.h>` | スレッドから安全に使える変数 | C11 |
| `<stdbool.h>` | `bool`・`true`・`false`（関数はない） | C99 |
| `<stddef.h>` | `size_t`・`NULL`・`offsetof` | C89 |
| `<stdint.h>` | `int32_t` など大きさの決まった整数型（関数はない） | C99 |
| `<stdio.h>` | 入出力とファイル | C89 |
| `<stdlib.h>` | 数値の変換、メモリ、乱数、並べ替え、終了 | C89 |
| `<stdnoreturn.h>` | `noreturn`（関数はない） | C11 |
| `<string.h>` | 文字列とメモリの操作 | C89 |
| `<tgmath.h>` | 型に合わせて数学関数を選ぶマクロ | C99 |
| `<threads.h>` | スレッド | C11 |
| `<time.h>` | 日付と時刻 | C89 |
| `<uchar.h>` | UTF-16・UTF-32 の文字 | C11 |
| `<wchar.h>` | ワイド文字列 | C95 |
| `<wctype.h>` | ワイド文字の種類を調べる・変える | C95 |

> `<complex.h>`・`<stdatomic.h>`・`<threads.h>` は、C11 以降では備えなくてもよいことになっています。処理系によっては使えません。

## 11.3 入出力 — `<stdio.h>`

| 関数 | すること | 戻り値 |
|------|----------|--------|
| [`fopen`](12-stdlib-io-string.md#fopen) | ファイルを開く | `FILE *`。失敗は `NULL` |
| [`fclose`](12-stdlib-io-string.md#fclose) | ファイルを閉じる | `0`。失敗は `EOF` |
| [`freopen`](12-stdlib-io-string.md#freopen) | ストリームを別のファイルにつなぎ替える | `FILE *`。失敗は `NULL` |
| [`fflush`](12-stdlib-io-string.md#fflush) | たまっている出力を書き出す | `0`。失敗は `EOF` |
| [`setvbuf`・`setbuf`](12-stdlib-io-string.md#setvbuf--setbuf) | バッファの使い方を変える | `setvbuf` は成功で `0`。`setbuf` はなし |
| [`remove`](12-stdlib-io-string.md#remove) | ファイルを削除する | 成功で `0` |
| [`rename`](12-stdlib-io-string.md#rename) | ファイルの名前を変える | 成功で `0` |
| [`tmpfile`](12-stdlib-io-string.md#tmpfile) | 一時ファイルを作る | `FILE *`。失敗は `NULL` |
| [`tmpnam`](12-stdlib-io-string.md#tmpnam) | 一時ファイルの名前を作る（使わない方がよい） | 名前。失敗は `NULL` |
| [`printf`](12-stdlib-io-string.md#printf) | 書式に従って表示する | 出力した文字数。失敗は負 |
| [`fprintf`](12-stdlib-io-string.md#fprintf) | 書式に従ってファイルに書く | 出力した文字数。失敗は負 |
| [`snprintf`](12-stdlib-io-string.md#snprintf) | 上限付きで文字列を作る | 全部書けた場合の文字数。失敗は負 |
| [`sprintf`](12-stdlib-io-string.md#sprintf) | 文字列を作る（上限なし） | 書いた文字数。失敗は負 |
| [`vprintf`・`vfprintf`・`vsnprintf`・`vsprintf`](12-stdlib-io-string.md#vprintf--vfprintf--vsnprintf--vsprintf) | `va_list` で受け取る版 | 元の関数と同じ |
| [`scanf`](12-stdlib-io-string.md#scanf) | キーボードから書式に従って読む | 代入できた項目数。`EOF` もある |
| [`sscanf`](12-stdlib-io-string.md#sscanf) | 文字列から読み取る | 代入できた項目数。`EOF` もある |
| [`fscanf`](12-stdlib-io-string.md#fscanf) | ファイルから書式に従って読む | 代入できた項目数。`EOF` もある |
| [`vscanf`・`vfscanf`・`vsscanf`](12-stdlib-io-string.md#vscanf--vfscanf--vsscanf) | `va_list` で受け取る版 | 元の関数と同じ |
| [`fgets`](12-stdlib-io-string.md#fgets) | 1行読む | 読み込み先。終わりか失敗は `NULL` |
| [`fputs`](12-stdlib-io-string.md#fputs) | 文字列を書く（改行なし） | 0 以上。失敗は `EOF` |
| [`puts`](12-stdlib-io-string.md#puts) | 文字列を表示する（改行あり） | 0 以上。失敗は `EOF` |
| [`fgetc`・`getc`](12-stdlib-io-string.md#fgetc--getc) | 1文字読む | 文字（`int`）。終わりか失敗は `EOF` |
| [`getchar`](12-stdlib-io-string.md#getchar) | キーボードから1文字読む | 文字（`int`）。終わりか失敗は `EOF` |
| [`fputc`・`putc`](12-stdlib-io-string.md#fputc--putc) | 1文字書く | 書いた文字。失敗は `EOF` |
| [`putchar`](12-stdlib-io-string.md#putchar) | 1文字表示する | 書いた文字。失敗は `EOF` |
| [`ungetc`](12-stdlib-io-string.md#ungetc) | 読んだ文字を戻す | 戻した文字。失敗は `EOF` |
| [`fwrite`](12-stdlib-io-string.md#fwrite) | バイナリで書く | 書けた要素の数 |
| [`fread`](12-stdlib-io-string.md#fread) | バイナリで読む | 読めた要素の数 |
| [`fseek`](12-stdlib-io-string.md#fseek) | 読み書きの位置を動かす | 成功で `0` |
| [`ftell`](12-stdlib-io-string.md#ftell) | 今の位置を調べる | 位置。失敗は `-1L` |
| [`rewind`](12-stdlib-io-string.md#rewind) | 先頭に戻す | なし |
| [`fgetpos`・`fsetpos`](12-stdlib-io-string.md#fgetpos--fsetpos) | 位置を記録する・戻す | 成功で `0` |
| [`feof`](12-stdlib-io-string.md#feof) | 終わりに達したか調べる | 達していれば `0` 以外 |
| [`ferror`](12-stdlib-io-string.md#ferror) | エラーが起きたか調べる | 起きていれば `0` 以外 |
| [`clearerr`](12-stdlib-io-string.md#clearerr) | 終わりとエラーの記録を消す | なし |
| [`perror`](12-stdlib-io-string.md#perror) | エラーの理由を表示する | なし |

## 11.4 文字列・文字 — `<string.h>`・`<ctype.h>`

### string.h の関数

| 関数 | すること | 戻り値 |
|------|----------|--------|
| [`strlen`](12-stdlib-io-string.md#strlen) | 長さを調べる | バイト数（`'\0'` を除く） |
| [`strcpy`](12-stdlib-io-string.md#strcpy) | コピーする（上限なし） | コピー先 |
| [`strncpy`](12-stdlib-io-string.md#strncpy) | 最大 n バイトをコピーする | コピー先 |
| [`strcat`](12-stdlib-io-string.md#strcat) | つなぐ（上限なし） | つないだ先 |
| [`strncat`](12-stdlib-io-string.md#strncat) | 最大 n バイトをつなぐ | つないだ先 |
| [`strcmp`](12-stdlib-io-string.md#strcmp) | 比べる | 同じなら `0`、前なら負、後ろなら正 |
| [`strncmp`](12-stdlib-io-string.md#strncmp) | 先頭の n バイトを比べる | `strcmp` と同じ |
| [`strcoll`](12-stdlib-io-string.md#strcoll) | 地域の並び順で比べる | `strcmp` と同じ |
| [`strxfrm`](12-stdlib-io-string.md#strxfrm) | `strcoll` 用の形に変換する | 変換後の長さ |
| [`strchr`](12-stdlib-io-string.md#strchr) | 文字を前から探す | 位置。なければ `NULL` |
| [`strrchr`](12-stdlib-io-string.md#strrchr) | 文字を後ろから探す | 位置。なければ `NULL` |
| [`strstr`](12-stdlib-io-string.md#strstr) | 文字列を探す | 位置。なければ `NULL` |
| [`strpbrk`](12-stdlib-io-string.md#strpbrk) | どれかの文字を探す | 位置。なければ `NULL` |
| [`strspn`](12-stdlib-io-string.md#strspn) | 指定した文字だけが続く長さ | バイト数 |
| [`strcspn`](12-stdlib-io-string.md#strcspn) | 指定した文字が出るまでの長さ | バイト数 |
| [`strtok`](12-stdlib-io-string.md#strtok) | 区切り文字で分ける | 切り出した部分。終わりは `NULL` |
| [`memcpy`](12-stdlib-io-string.md#memcpy) | メモリをコピーする | コピー先 |
| [`memmove`](12-stdlib-io-string.md#memmove) | 重なっていてもよいコピー | コピー先 |
| [`memset`](12-stdlib-io-string.md#memset) | 同じ値で埋める | 埋めた領域 |
| [`memcmp`](12-stdlib-io-string.md#memcmp) | メモリを比べる | 同じなら `0`、違えば負か正 |
| [`memchr`](12-stdlib-io-string.md#memchr) | バイトを探す | 位置。なければ `NULL` |
| [`strerror`](12-stdlib-io-string.md#strerror) | エラー番号を文にする | 説明の文字列 |

### ctype.h の関数

| 関数 | すること | 戻り値 |
|------|----------|--------|
| [`isalpha`・`isdigit`・`isalnum`・`isupper`・`islower`・`isxdigit`・`isspace`・`isblank`・`ispunct`・`isprint`・`isgraph`・`iscntrl`](12-stdlib-io-string.md#調べる関数の一覧) | 文字の種類を調べる | 当てはまれば `0` 以外 |
| [`toupper`・`tolower`](12-stdlib-io-string.md#toupper--tolower) | 大文字・小文字に変える | 変えた文字 |

## 11.5 変換・メモリ・並べ替え・終了 — `<stdlib.h>`

| 関数 | すること | 戻り値 |
|------|----------|--------|
| `atoi`・`atol`・`atoll` | 文字列を整数にする（失敗がわからない） | 変換した値 |
| `atof` | 文字列を `double` にする（失敗がわからない） | 変換した値 |
| `strtol`・`strtoll` | 文字列を整数にする | 変換した値。範囲外は最大値か最小値 |
| `strtoul`・`strtoull` | 文字列を符号なし整数にする | 変換した値。範囲外は最大値 |
| `strtod`・`strtof`・`strtold` | 文字列を小数にする | 変換した値 |
| `malloc` | メモリを確保する | ポインタ。失敗は `NULL` |
| `calloc` | メモリを確保して 0 にする | ポインタ。失敗は `NULL` |
| `realloc` | 大きさを変える | ポインタ。失敗は `NULL` |
| `free` | メモリを返す | なし |
| `aligned_alloc` | アドレスをそろえて確保する（C11） | ポインタ。失敗は `NULL` |
| `qsort` | 並べ替える | なし |
| `bsearch` | 並んだ配列から探す | 要素。なければ `NULL` |
| `abs`・`labs`・`llabs` | 整数の絶対値 | 絶対値 |
| `div`・`ldiv`・`lldiv` | 商と余り | `quot` と `rem` の構造体 |
| `srand` | 乱数の種を決める | なし |
| `rand` | 疑似乱数を作る | `0`〜`RAND_MAX` |
| `exit` | 正常に終える | 戻らない |
| `atexit` | 終了時に呼ぶ関数を登録する | 成功で `0` |
| `abort` | 異常終了させる | 戻らない |
| `_Exit` | 後始末せずに終える（C99） | 戻らない |
| `quick_exit`・`at_quick_exit` | 専用の後始末だけで終える（C11） | 戻らない・成功で `0` |
| `getenv` | 環境変数を調べる | 値。なければ `NULL` |
| `system` | OS のコマンドを実行する | 処理系による |
| `mblen`・`mbtowc`・`wctomb` | マルチバイト文字を1文字ずつ扱う | バイト数。失敗は `-1` |
| `mbstowcs`・`wcstombs` | 文字列をまとめて変換する | 変換した数。失敗は `(size_t)-1` |

## 11.6 数学・時刻・そのほか

### 数学 — `<math.h>`

| 関数 | 求めるもの（戻り値） |
|------|----------------------|
| `fabs` | 絶対値 |
| `sqrt`・`cbrt` | 平方根・立方根 |
| `pow` | べき乗 |
| `hypot` | 直角三角形の斜辺 |
| `exp`・`exp2`・`expm1` | 指数 |
| `log`・`log10`・`log2`・`log1p` | 対数 |
| `sin`・`cos`・`tan` | 三角関数 |
| `asin`・`acos`・`atan`・`atan2` | 角度（ラジアン） |
| `sinh`・`cosh`・`tanh`・`asinh`・`acosh`・`atanh` | 双曲線関数と逆 |
| `ceil`・`floor`・`trunc`・`round` | 切り上げ・切り捨て・四捨五入 |
| `lround`・`llround` | 四捨五入した整数型の値 |
| `rint`・`nearbyint`・`lrint`・`llrint` | 今の丸め方で整数にした値 |
| `fmod`・`remainder`・`remquo` | 余り |
| `fmax`・`fmin`・`fdim`・`fma` | 大きい方・小さい方・正の差・積和 |
| `modf` | 小数の部分（整数の部分は引数に入る） |
| `frexp`・`ldexp`・`scalbn`・`scalbln` | 2 の累乗で分けた・組み立てた値 |
| `logb`・`ilogb` | 指数の部分 |
| `erf`・`erfc`・`tgamma`・`lgamma` | 誤差関数・ガンマ関数 |
| `copysign`・`nan`・`nextafter`・`nexttoward` | 符号を変えた値・NaN・隣の値 |
| `isnan`・`isinf`・`isfinite`・`isnormal`・`signbit`・`fpclassify` | 小数の種類 |
| `isgreater`・`isgreaterequal`・`isless`・`islessequal`・`islessgreater`・`isunordered` | NaN でも例外を立てない比較の結果 |

`float` 用は名前の後ろに `f`、`long double` 用は `l` が付きます（`sqrtf`、`sqrtl` など）。最後の2行のマクロには付きません。

### 日付と時刻 — `<time.h>`

| 関数 | すること | 戻り値 |
|------|----------|--------|
| `time` | 今の時刻を調べる | 時刻。失敗は `(time_t)-1` |
| `localtime`・`gmtime` | 年月日などに分ける | `struct tm *`。失敗は `NULL` |
| `strftime` | 好きな形の文字列にする | 文字数。入りきらなければ `0` |
| `mktime` | 年月日を `time_t` にする | 時刻。失敗は `(time_t)-1` |
| `difftime` | 時刻の差を求める | 秒数（`double`） |
| `clock` | 使ったプロセッサ時間を調べる | 時間。失敗は `(clock_t)-1` |
| `timespec_get` | ナノ秒まで調べる（C11） | 成功で `base` の値、失敗で `0` |
| `asctime`・`ctime` | 決まった形の文字列にする | 文字列 |

### そのほか

| 必要なヘッダ | 関数・マクロ | すること | 戻り値 |
|--------------|--------------|----------|--------|
| `<assert.h>` | `assert` | 条件を確かめる | なし |
| `<assert.h>` | `static_assert` | コンパイル時に確かめる（C11） | なし |
| `<errno.h>` | `errno` | 失敗の理由の番号 | 番号（変数のように使う） |
| `<stdarg.h>` | `va_start`・`va_arg`・`va_copy`・`va_end` | 可変長引数を取り出す | `va_arg` は引数の値 |
| `<stddef.h>` | `offsetof` | メンバの位置を調べる | バイト数 |
| `<signal.h>` | `signal` | シグナルの動作を決める | 前の設定。失敗は `SIG_ERR` |
| `<signal.h>` | `raise` | シグナルを送る | 成功で `0` |
| `<setjmp.h>` | `setjmp`・`longjmp` | 関数をまたいで戻る | `setjmp` は最初 `0` |
| `<locale.h>` | `setlocale` | 地域の設定を変える | 地域の名前。失敗は `NULL` |
| `<locale.h>` | `localeconv` | 数字の書き方を調べる | `struct lconv *` |

## 11.7 そのほかのヘッダの関数

使う機会が少ないヘッダの関数です。

### `<wchar.h>` — ワイド文字列

| 分類 | 関数 | 戻り値の考え方 |
|------|------|----------------|
| 書式付き入出力 | `wprintf` `fwprintf` `swprintf` `vwprintf` `vfwprintf` `vswprintf` `wscanf` `fwscanf` `swscanf` `vwscanf` `vfwscanf` `vswscanf` | `printf`・`scanf` の仲間と同じ。ただし `swprintf` と `vswprintf` は、入りきらないと**負の値** |
| 文字と行の入出力 | `fgetwc` `getwc` `getwchar` `fputwc` `putwc` `putwchar` `ungetwc` `fgetws` `fputws` | 1文字のものは失敗すると `WEOF`。`fgetws` は `NULL`、`fputws` は `EOF` |
| 入出力の向き | `fwide` | ワイド文字用なら正、バイト用なら負、未定なら `0` |
| 数値への変換 | `wcstol` `wcstoll` `wcstoul` `wcstoull` `wcstod` `wcstof` `wcstold` | `strtol`・`strtod` の仲間と同じ |
| 長さ・コピー・連結 | `wcslen` `wcscpy` `wcsncpy` `wcscat` `wcsncat` | `strlen`・`strcpy` などと同じ |
| 比較・検索・分割 | `wcscmp` `wcsncmp` `wcscoll` `wcsxfrm` `wcschr` `wcsrchr` `wcsstr` `wcspbrk` `wcsspn` `wcscspn` `wcstok` | `strcmp`・`strchr` などと同じ。`wcstok` は引数が1つ多い |
| メモリ | `wmemcpy` `wmemmove` `wmemset` `wmemcmp` `wmemchr` | `memcpy` などと同じ。大きさは `wchar_t` の個数 |
| 時刻 | `wcsftime` | `strftime` と同じ |
| マルチバイトとの変換 | `btowc` `wctob` `mbsinit` `mbrlen` `mbrtowc` `wcrtomb` `mbsrtowcs` `wcsrtombs` | 変換した数など。正しくない文字は `(size_t)-1`（`btowc` は `WEOF`、`wctob` は `EOF`） |

### `<wctype.h>` — ワイド文字の種類

| 関数 | 戻り値 |
|------|--------|
| `iswalpha` `iswdigit` `iswalnum` `iswupper` `iswlower` `iswxdigit` `iswspace` `iswblank` `iswpunct` `iswprint` `iswgraph` `iswcntrl` | 当てはまれば `0` 以外 |
| `towupper` `towlower` | 変えた文字 |
| `wctype` `iswctype` | 名前で種類を選んで調べる。`iswctype` は当てはまれば `0` 以外 |
| `wctrans` `towctrans` | 名前で変え方を選ぶ。`towctrans` は変えた文字 |

### `<complex.h>` — 複素数

| 関数 | 戻り値 |
|------|--------|
| `cabs` `carg` `creal` `cimag` | 絶対値・偏角・実部・虚部（`double`） |
| `conj` `cproj` | 共役・リーマン球面への射影 |
| `csqrt` `cpow` `cexp` `clog` | 平方根・べき乗・指数・対数 |
| `csin` `ccos` `ctan` `casin` `cacos` `catan` | 三角関数と逆 |
| `csinh` `ccosh` `ctanh` `casinh` `cacosh` `catanh` | 双曲線関数と逆 |
| `CMPLX`（C11 のマクロ） | 実部と虚部から作った複素数 |

### `<fenv.h>` — 小数の計算環境

| 関数 | 戻り値 |
|------|--------|
| `fegetround` | 今の丸め方。わからなければ負 |
| `fesetround` | 成功で `0` |
| `fetestexcept` | 起きている例外の組み合わせ |
| `feclearexcept` `feraiseexcept` `fegetexceptflag` `fesetexceptflag` | 成功で `0` |
| `fegetenv` `fesetenv` `feholdexcept` `feupdateenv` | 成功で `0` |

### `<inttypes.h>` — 一番大きな整数型

| 関数 | 戻り値 |
|------|--------|
| `imaxabs` `imaxdiv` | 絶対値・商と余り |
| `strtoimax` `strtoumax` | 変換した値 |
| `wcstoimax` `wcstoumax` | 変換した値（ワイド文字列用） |

### `<uchar.h>` — UTF-16・UTF-32（C11）

| 関数 | 戻り値 |
|------|--------|
| `mbrtoc16` `mbrtoc32` | 読んだバイト数など。正しくない文字は `(size_t)-1`、途中で終わると `(size_t)-2` |
| `c16rtomb` `c32rtomb` | 書いたバイト数。正しくない文字は `(size_t)-1` |

### `<threads.h>` — スレッド（C11）

| 分類 | 関数 | 戻り値 |
|------|------|--------|
| スレッド | `thrd_create` `thrd_join` `thrd_detach` | 成功で `thrd_success` |
| スレッド | `thrd_current` `thrd_equal` | 自分の識別子・同じなら `0` 以外 |
| スレッド | `thrd_sleep` | 時間どおりなら `0`、シグナルで中断すると `-1` |
| スレッド | `thrd_yield` `thrd_exit` | なし |
| ミューテックス | `mtx_init` `mtx_lock` `mtx_unlock` `mtx_trylock` `mtx_timedlock` | 成功で `thrd_success`。`mtx_trylock` は使用中なら `thrd_busy`、`mtx_timedlock` は時間切れなら `thrd_timedout` |
| ミューテックス | `mtx_destroy` | なし |
| 条件変数 | `cnd_init` `cnd_wait` `cnd_timedwait` `cnd_signal` `cnd_broadcast` | 成功で `thrd_success` |
| 条件変数 | `cnd_destroy` | なし |
| スレッドごとの値 | `tss_create` `tss_set` | 成功で `thrd_success` |
| スレッドごとの値 | `tss_get` `tss_delete` | 値（失敗は `0`）・なし |
| 1回だけ実行 | `call_once` | なし |

### `<stdatomic.h>` — アトミック操作（C11）

| 関数 | 戻り値 |
|------|--------|
| `atomic_load` | 今の値 |
| `atomic_store` `atomic_init` | なし |
| `atomic_exchange` | 入れ替える前の値 |
| `atomic_compare_exchange_strong` `atomic_compare_exchange_weak` | 入れ替えたら真、値が違えば偽 |
| `atomic_fetch_add` `atomic_fetch_sub` `atomic_fetch_or` `atomic_fetch_xor` `atomic_fetch_and` | 計算する前の値 |
| `atomic_flag_test_and_set` | 前の状態 |
| `atomic_flag_clear` `atomic_thread_fence` `atomic_signal_fence` | なし |
| `atomic_is_lock_free` | ロックを使わない処理なら `0` 以外 |
| `kill_dependency`（マクロ） | 渡した値 |

`atomic_load`・`atomic_store`・`atomic_exchange`・`atomic_compare_exchange_*`・`atomic_fetch_*`・`atomic_flag_*` には、メモリの順序を指定できる `_explicit` 付きの版もあります。

## 11.8 C23 で加わった主なもの

C17 までの設定では使えないか、OS や処理系の独自の関数として用意されています。

| 必要なヘッダ | 関数 | すること | 戻り値 |
|--------------|------|----------|--------|
| `<string.h>` | `strdup` `strndup` | メモリを確保して文字列を写す | 新しい文字列（使い終わったら `free`）。失敗は `NULL` |
| `<string.h>` | `memccpy` | 指定したバイトが出るまでコピーする | そのバイトの次の位置。出なければ `NULL` |
| `<string.h>` | `memset_explicit` | 省かれない `memset`（パスワードを消すとき） | 埋めた領域 |
| `<time.h>` | `gmtime_r` `localtime_r` | 結果の入れ物を渡す `gmtime`・`localtime` | 渡した入れ物。失敗は `NULL` |
| `<time.h>` | `timespec_getres` | `timespec_get` の細かさを調べる | 使えれば `base` の値 |
| `<uchar.h>` | `mbrtoc8` `c8rtomb` | UTF-8 の文字を変換する | `mbrtoc16`・`c16rtomb` と同じ考え方 |
| `<stdckdint.h>` | `ckd_add` `ckd_sub` `ckd_mul` | 桁あふれを調べながら計算する | あふれたら真 |
| `<stdbit.h>` | `stdc_count_ones` など | ビットの数や位置を調べる | 数や位置 |

## 11.9 使わない方がよい関数と代わり

| 関数 | 問題 | 代わり |
|------|------|--------|
| `gets` | 長さを制限できず、必ずあふれる恐れがある。**C11 で削除された** | [`fgets`](12-stdlib-io-string.md#fgets) |
| `strcpy` `strcat` `sprintf` | 書き込み先の大きさを確認しない | [`snprintf`](12-stdlib-io-string.md#snprintf) |
| `scanf("%s", ...)` | 長さを制限しないとあふれる | `%19s` のように長さを書くか [`fgets`](12-stdlib-io-string.md#fgets) |
| `strncpy` | `'\0'` が付かないことがある | [`snprintf`](12-stdlib-io-string.md#snprintf) か、自分で `'\0'` を付ける |
| `atoi` `atof` | 失敗がわからない | `strtol`・`strtod` |
| `tmpnam` | 開く前に、同じ名前のファイルを作られる恐れがある | [`tmpfile`](12-stdlib-io-string.md#tmpfile) |
| `rand` | 予測できるので、秘密の値には使えない | OS の乱数（Linux は `getrandom`、Windows は `BCryptGenRandom`） |
| `system` | コマンドインジェクションになりやすい | [シェルを通さない方法](10-os-commands.md) |
| `asctime` `ctime` | C23 で非推奨になった | `strftime` |

## 11.10 どの環境でも使えるとは限らないもの

次のものはよく見かけますが、C17 の標準ライブラリで必ず使えるものではありません。OS やコンパイラによって使えたり使えなかったりします。

| 名前 | 正体 | 必要なヘッダ |
|------|------|--------------|
| `getch` `kbhit` | Windows の独自の関数。今の名前は `_getch`・`_kbhit` | `<conio.h>` |
| `itoa` | Windows などの独自の関数。標準の方法は `snprintf` | `<stdlib.h>` |
| `Sleep` | Windows の API（ミリ秒） | `<windows.h>` |
| `sleep` | POSIX の関数（秒） | `<unistd.h>` |
| `popen` `pclose` | POSIX の関数。Windows は `_popen`・`_pclose` | `<stdio.h>` |
| `strcasecmp` | POSIX の関数。Windows は `_stricmp` | `<strings.h>`（`_stricmp` は `<string.h>`） |
| `strtok_r` | POSIX の関数。Windows は `strtok_s` | `<string.h>` |
| `strcpy_s` `fopen_s` など `_s` 付き | C11 の付属書 K の関数。備えなくてもよいことになっている。Visual C++ にはあるが、gcc で使う glibc にはない | `<string.h>`・`<stdio.h>` など（元の関数と同じ） |
| `M_PI` | 円周率。POSIX などの拡張 | `<math.h>` |
| `fork` `open` `read` `write` | POSIX の関数（Linux などの OS の機能） | `<unistd.h>`（`open` は `<fcntl.h>`） |

## 参考資料

- [N1570（C11 の規格の草案）](https://port70.net/~nsz/c/c11/n1570.html)：第7章と付属書 B（ライブラリの一覧）
- [cppreference: C Standard Library headers](https://en.cppreference.com/w/c/header.html)
- [cppreference: C23](https://en.cppreference.com/w/c/23.html)
- [Microsoft Learn: CRT のセキュリティ機能](https://learn.microsoft.com/en-us/cpp/c-runtime-library/security-features-in-the-crt)

---

[← 前: OS コマンドの呼び出しと疑似コマンドの作成](10-os-commands.md) | [目次](../index.md) | [次: 標準関数の使用例（入出力・文字列・文字） →](12-stdlib-io-string.md)
