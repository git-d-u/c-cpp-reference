# C言語 12. 標準関数の使用例（入出力・文字列・文字）

[← 前: 標準ライブラリ関数一覧とヘッダ](11-stdlib-list.md) | [目次](../index.md) | [C++ 1. 基本 →](../cpp/01-basics.md)

---

`<stdio.h>`・`<string.h>`・`<ctype.h>` の関数を、1つずつ「書式・戻り値・使用例」で説明します。
関数名から探すときは [標準ライブラリ関数一覧とヘッダ](11-stdlib-list.md) を使ってください。

**使用例の読み方**

- `#include` と `main` は省いています。`main` の中に書き、見出しにあるヘッダを先頭で読み込んでください。`main` まで書いてある例は、そのまま動きます。
- `// =>` の後ろは、画面に表示される内容です。
- `// 入力:` の後ろは、実行中にキーボードから入力する内容です。
- 例を短くするため、`fopen` などの失敗の確認を省いているところがあります。実際のプログラムでは必ず確認してください（書き方は [`fopen`](#fopen) の例）。

## 12.1 stdio.h — ファイルを開く・閉じる

```c
#include <stdio.h>
```

### fopen

ファイルを開く。

- **書式**: `FILE *fopen(const char *filename, const char *mode);`
- **戻り値**: 成功するとファイルを操作するための `FILE *`。失敗すると `NULL`。
- **注意**: `"w"` は既存の内容を消す。モードの一覧は [標準ライブラリのファイル操作](08-stdlib.md#ファイル操作) を参照。

```c
FILE *fp = fopen("demo.txt", "w");
if (fp == NULL) {              // 戻り値を必ず確認する
    perror("demo.txt");
    return 1;
}
fputs("apple\nbanana\n", fp);
fclose(fp);
```

### fclose

ファイルを閉じる。バッファに残っている出力もここで書き出される。

- **書式**: `int fclose(FILE *stream);`
- **戻り値**: 成功すると `0`。失敗すると `EOF`。
- **注意**: 閉じた後の `FILE *` は使えない。書き込みの失敗が閉じるときにわかることもあるので、大事なデータでは戻り値も確認する。

```c
FILE *fp = fopen("demo.txt", "w");
fputs("apple\n", fp);
if (fclose(fp) == EOF) {
    perror("fclose");
} else {
    puts("保存しました");      // => 保存しました
}
```

### freopen

すでに開いているストリームを、別のファイルにつなぎ替える。`stdout` をファイルに向けるときなどに使う。

- **書式**: `FILE *freopen(const char *filename, const char *mode, FILE *stream);`
- **戻り値**: 成功すると `stream` の値。失敗すると `NULL`。

```c
#include <stdio.h>

int main(void)
{
    if (freopen("log.txt", "w", stdout) == NULL) {
        perror("log.txt");
        return 1;
    }
    printf("この行は画面ではなく log.txt に入る\n");
    return 0;
}
```

### fflush

出力バッファにたまっている内容を書き出す。

- **書式**: `int fflush(FILE *stream);`
- **戻り値**: 成功すると `0`。書き込みエラーなら `EOF`。
- **注意**: `NULL` を渡すと、出力用のストリームをすべて書き出す。`fflush(stdin)` のように入力用に使ったときの動作は、C の規格では決まっていない（未定義）。

```c
printf("処理中...");           // 改行がないと、すぐには表示されないことがある
fflush(stdout);                // ここで確実に表示される
printf("完了\n");              // => 処理中...完了
```

### setvbuf / setbuf

バッファの使い方を変える。

- **書式**: `int setvbuf(FILE *stream, char *buf, int mode, size_t size);`
- **書式**: `void setbuf(FILE *stream, char *buf);`
- **戻り値**: `setvbuf` は成功すると `0`、失敗すると `0` 以外。`setbuf` は戻り値なし。
- **モード**: `_IOFBF`（いっぱいになるまでためる）、`_IOLBF`（1行ごと）、`_IONBF`（ためない）
- **注意**: ストリームを開いた後、読み書きを始める前に呼ぶ。

```c
FILE *fp = fopen("demo.log", "w");
if (setvbuf(fp, NULL, _IONBF, 0) != 0) {   // すぐ書き出す設定にする
    puts("設定できませんでした");
}
fputs("start\n", fp);
fclose(fp);
```

### remove

ファイルを削除する。

- **書式**: `int remove(const char *filename);`
- **戻り値**: 成功すると `0`。失敗すると `0` 以外。

```c
FILE *fp = fopen("old.txt", "w");
fclose(fp);

printf("%d\n", remove("old.txt"));       // => 0
if (remove("old.txt") != 0) {
    puts("もう無いので失敗");            // => もう無いので失敗
}
```

### rename

ファイルの名前を変える。

- **書式**: `int rename(const char *old, const char *new);`
- **戻り値**: 成功すると `0`。失敗すると `0` 以外で、元の名前のまま残る。
- **注意**: 新しい名前のファイルがすでにあるときの動作は、処理系によって違う。

```c
FILE *fp = fopen("before.txt", "w");
fclose(fp);
remove("after.txt");                     // 同じ名前があれば先に消しておく

if (rename("before.txt", "after.txt") == 0) {
    puts("名前を変えました");            // => 名前を変えました
}
remove("after.txt");
```

### tmpfile

一時ファイルを作って開く。閉じるかプログラムが正常に終わると、自動で消える。

- **書式**: `FILE *tmpfile(void);`
- **戻り値**: 成功すると `FILE *`（モードは `"wb+"`）。失敗すると `NULL`。
- **注意**: Windows の C ライブラリでは、ファイルをドライブの一番上（ルート）に作ると説明されている。書き込む権限がないと失敗するので、`NULL` を必ず確認する。

```c
FILE *fp = tmpfile();
if (fp != NULL) {
    char buf[16];
    fputs("work", fp);
    rewind(fp);                          // 先頭に戻して読み直す
    if (fgets(buf, sizeof buf, fp) != NULL) {
        printf("%s\n", buf);             // => work
    }
    fclose(fp);                          // ここで消える
}
```

### tmpnam

使われていないファイル名を作る。

- **書式**: `char *tmpnam(char *s);`
- **戻り値**: 作った名前の文字列。作れなければ `NULL`。`s` が `NULL` のときは内部の領域を返し、次の呼び出しで書き換わる。
- **注意**: **使わない方がよい。** 名前を作ってから開くまでの間に、他のプログラムが同じ名前のファイルを作れてしまう。代わりに [`tmpfile`](#tmpfile) を使う。

```c
char name[L_tmpnam];                     // 必要な大きさは L_tmpnam
if (tmpnam(name) != NULL) {
    printf("%s\n", name);                // 表示される名前は毎回変わる
}
```

## 12.2 stdio.h — 書式付きの出力

### printf

書式に従って画面（標準出力）に表示する。

- **書式**: `int printf(const char *format, ...);`
- **戻り値**: 出力した文字数（バイト数）。失敗すると負の値。
- **注意**: 書式指定子は [printf の書式指定子](08-stdlib.md#printf-の書式指定子) を参照。`printf(str)` のように、外から来た文字列を書式として渡すと脆弱性になる。必ず `printf("%s", str)` と書く。

```c
int n = printf("%s: %d\n", "score", 85);   // => score: 85
printf("%d\n", n);                         // => 10
```

（`score: 85` の 9 文字と改行で 10）

### fprintf

書式に従ってファイルなどのストリームに書き出す。

- **書式**: `int fprintf(FILE *stream, const char *format, ...);`
- **戻り値**: 出力した文字数。失敗すると負の値。

```c
FILE *fp = fopen("demo.csv", "w");
fprintf(fp, "%s,%d\n", "apple", 120);      // ファイルに書く
fclose(fp);

fprintf(stderr, "エラー: %d\n", 404);      // エラー出力に書く
```

### snprintf

書式に従って文字列を作る。書き込む大きさの上限を指定できる。

- **書式**: `int snprintf(char *s, size_t n, const char *format, ...);`（C99）
- **戻り値**: **全部書けたとした場合の**文字数（`'\0'` を除く）。失敗すると負の値。戻り値が `n` 以上なら、途中で切れている。
- **注意**: `n` が 0 でなければ、切れたときも末尾に `'\0'` が付く。

```c
char buf[8];
int n = snprintf(buf, sizeof buf, "%s-%d", "item", 12345);
printf("%s\n", buf);                       // => item-12
printf("%d\n", n);                         // => 10
if (n < 0 || (size_t)n >= sizeof buf) {
    puts("途中で切れた");                  // => 途中で切れた
}
```

### sprintf

書式に従って文字列を作る。大きさは確認しない。

- **書式**: `int sprintf(char *s, const char *format, ...);`
- **戻り値**: 書き込んだ文字数（`'\0'` を除く）。失敗すると負の値。
- **注意**: 配列より長くなると**バッファオーバーフロー**になる。[`snprintf`](#snprintf) を使う。

```c
char buf[32];
int n = sprintf(buf, "%04d-%02d", 2026, 5);
printf("%s %d\n", buf, n);                 // => 2026-05 7
```

### vprintf / vfprintf / vsnprintf / vsprintf

可変長引数を `va_list` で受け取る版。自分で `printf` のような関数を作るときに使う。

- **書式**: `int vprintf(const char *format, va_list arg);`
- **書式**: `int vfprintf(FILE *stream, const char *format, va_list arg);`
- **書式**: `int vsnprintf(char *s, size_t n, const char *format, va_list arg);`（C99）
- **書式**: `int vsprintf(char *s, const char *format, va_list arg);`
- **戻り値**: それぞれ `printf`・`fprintf`・`snprintf`・`sprintf` と同じ。
- **必要なヘッダ**: `<stdio.h>` と `<stdarg.h>`

```c
#include <stdio.h>
#include <stdarg.h>

/* 先頭に [LOG] を付けて表示する */
static int log_printf(const char *format, ...)
{
    va_list args;
    va_start(args, format);
    printf("[LOG] ");
    int n = vprintf(format, args);
    va_end(args);
    return n;
}

int main(void)
{
    log_printf("%s=%d\n", "retry", 3);     // => [LOG] retry=3
    return 0;
}
```

## 12.3 stdio.h — 書式付きの入力

### scanf

キーボード（標準入力）から書式に従って読み込む。

- **書式**: `int scanf(const char *format, ...);`
- **戻り値**: **代入できた項目の数**。1つも変換しないうちに入力が終わるか読み込みエラーになると `EOF`。
- **注意**: 変数には `&` を付けて渡す。`%s` は長さを指定しないとあふれるので、`char name[20]` なら `%19s` と書く。

```c
#include <stdio.h>

int main(void)
{
    char name[20];
    int age;
    // 入力: taro 20
    if (scanf("%19s %d", name, &age) != 2) {   // 2項目読めたか確認する
        puts("入力が正しくありません");
        return 1;
    }
    printf("%s は %d 歳\n", name, age);        // => taro は 20 歳
    return 0;
}
```

### sscanf

文字列から書式に従って読み取る。

- **書式**: `int sscanf(const char *s, const char *format, ...);`
- **戻り値**: 代入できた項目の数。1つも変換しないうちに文字列の終わりに来ると `EOF`。
- **注意**: `%d` は、数値が型の範囲を超えたときの動作が決まっていない（未定義）。外から来た数値には `strtol` の方が安全。

```c
int y, m, d;
int n = sscanf("2026-05-09", "%d-%d-%d", &y, &m, &d);
printf("%d項目: %d年%d月%d日\n", n, y, m, d);   // => 3項目: 2026年5月9日

printf("%d\n", sscanf("abc", "%d", &y));        // => 0
printf("%s\n", sscanf("", "%d", &y) == EOF ? "EOF" : "読めた");  // => EOF
```

### fscanf

ファイルから書式に従って読み込む。

- **書式**: `int fscanf(FILE *stream, const char *format, ...);`
- **戻り値**: 代入できた項目の数。1つも変換しないうちにファイルが終わるか読み込みエラーになると `EOF`。

```c
FILE *fp = fopen("demo.txt", "w");
fputs("apple 120\nbanana 80\n", fp);
fclose(fp);

fp = fopen("demo.txt", "r");
char name[20];
int price;
while (fscanf(fp, "%19s %d", name, &price) == 2) {   // 2項目読めた間だけ続ける
    printf("%s=%d\n", name, price);
}
// => apple=120
// => banana=80
fclose(fp);
```

### vscanf / vfscanf / vsscanf

`scanf` の仲間を、可変長引数を `va_list` で受け取る形にしたもの（C99）。

- **書式**: `int vscanf(const char *format, va_list arg);`
- **書式**: `int vfscanf(FILE *stream, const char *format, va_list arg);`
- **書式**: `int vsscanf(const char *s, const char *format, va_list arg);`
- **戻り値**: それぞれ `scanf`・`fscanf`・`sscanf` と同じ。
- **必要なヘッダ**: `<stdio.h>` と `<stdarg.h>`

```c
#include <stdio.h>
#include <stdarg.h>

/* 期待した数だけ読めたら 1、読めなければ 0 を返す */
static int parse(const char *s, int expected, const char *format, ...)
{
    va_list args;
    va_start(args, format);
    int n = vsscanf(s, format, args);
    va_end(args);
    return n == expected;
}

int main(void)
{
    int w, h;
    if (parse("640x480", 2, "%dx%d", &w, &h)) {
        printf("%d %d\n", w, h);               // => 640 480
    }
    return 0;
}
```

## 12.4 stdio.h — 文字と行の入出力

### fgets

1行読み込む。

- **書式**: `char *fgets(char *s, int n, FILE *stream);`
- **戻り値**: 成功すると `s`。1文字も読まないうちに終わりに来たか、読み込みエラーなら `NULL`。
- **注意**: 最大 `n - 1` 文字読み、`'\0'` を付ける。**改行も文字列に入る。**

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char buf[32];
    // 入力: hello
    if (fgets(buf, sizeof buf, stdin) != NULL) {
        buf[strcspn(buf, "\n")] = '\0';        // 末尾の改行を取る
        printf("[%s]\n", buf);                 // => [hello]
    }
    return 0;
}
```

### fputs

文字列をストリームに書き出す。改行は付かない。

- **書式**: `int fputs(const char *s, FILE *stream);`
- **戻り値**: 成功すると 0 以上の値。失敗すると `EOF`。

```c
fputs("改行は", stdout);
fputs("自分で付ける\n", stdout);       // => 改行は自分で付ける
```

### puts

文字列と改行を画面に表示する。

- **書式**: `int puts(const char *s);`
- **戻り値**: 成功すると 0 以上の値。失敗すると `EOF`。

```c
puts("改行が自動で付く");              // => 改行が自動で付く
```

### fgetc / getc

ストリームから1文字読む。

- **書式**: `int fgetc(FILE *stream);`
- **書式**: `int getc(FILE *stream);`
- **戻り値**: 読んだ文字（`unsigned char` を `int` にした値）。終わりかエラーなら `EOF`。
- **注意**: **`int` で受け取る。** `char` で受けると `EOF` と区別できなくなることがある。`getc` はマクロのことがあるので、引数に `fp++` のような式を書かない。

```c
FILE *fp = fopen("demo.txt", "w");
fputs("abc", fp);
fclose(fp);

fp = fopen("demo.txt", "r");
int c;                                 // char ではなく int
int count = 0;
while ((c = fgetc(fp)) != EOF) {
    count++;
}
fclose(fp);
printf("%d文字\n", count);             // => 3文字
```

### getchar

キーボード（標準入力）から1文字読む。

- **書式**: `int getchar(void);`
- **戻り値**: 読んだ文字。終わりかエラーなら `EOF`。

```c
#include <stdio.h>

int main(void)
{
    // 入力: y
    int c = getchar();
    if (c == 'y') {
        puts("はい");                  // => はい
    }
    return 0;
}
```

### fputc / putc

ストリームに1文字書く。

- **書式**: `int fputc(int c, FILE *stream);`
- **書式**: `int putc(int c, FILE *stream);`
- **戻り値**: 書いた文字。失敗すると `EOF`。

```c
for (char c = 'a'; c <= 'e'; c++) {
    fputc(c, stdout);
}
putc('\n', stdout);                    // => abcde
```

### putchar

画面に1文字表示する。

- **書式**: `int putchar(int c);`
- **戻り値**: 書いた文字。失敗すると `EOF`。

```c
int r = putchar('A');
putchar('\n');                         // => A
printf("%c\n", r);                     // => A
```

### ungetc

読んだ文字をストリームに戻す。次に読むと同じ文字が出てくる。

- **書式**: `int ungetc(int c, FILE *stream);`
- **戻り値**: 戻した文字。失敗すると `EOF`。
- **注意**: 続けて戻せることが保証されているのは1文字だけ。

```c
FILE *fp = fopen("demo.txt", "w");
fputs("123abc", fp);
fclose(fp);

fp = fopen("demo.txt", "r");
int c, value = 0;
while ((c = fgetc(fp)) >= '0' && c <= '9') {
    value = value * 10 + (c - '0');
}
ungetc(c, fp);                         // 数字ではなかった文字を戻す
printf("%d %c\n", value, fgetc(fp));   // => 123 a
fclose(fp);
```

## 12.5 stdio.h — まとめて読み書きする・位置を動かす

### fwrite

配列などをそのままの形（バイナリ）で書き出す。

- **書式**: `size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *stream);`
- **戻り値**: 書けた**要素の数**（バイト数ではない）。`nmemb` より少なければエラー。

```c
int a[3] = {10, 20, 30};
FILE *fp = fopen("demo.bin", "wb");
size_t n = fwrite(a, sizeof a[0], 3, fp);
fclose(fp);
printf("%zu\n", n);                    // => 3
```

### fread

バイナリのまま読み込む。

- **書式**: `size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);`
- **戻り値**: 読めた**要素の数**。`nmemb` より少なければ、ファイルの終わりかエラー。どちらかは [`feof`](#feof) と [`ferror`](#ferror) で調べる。

```c
int a[3] = {10, 20, 30}, b[5] = {0};
FILE *fp = fopen("demo.bin", "wb");
fwrite(a, sizeof a[0], 3, fp);
fclose(fp);

fp = fopen("demo.bin", "rb");
size_t n = fread(b, sizeof b[0], 5, fp);     // 5個読もうとする
printf("%zu個: %d %d %d\n", n, b[0], b[1], b[2]);   // => 3個: 10 20 30
fclose(fp);
```

### fseek

読み書きする位置を動かす。

- **書式**: `int fseek(FILE *stream, long offset, int whence);`
- **戻り値**: 成功すると `0`。失敗すると `0` 以外。
- **基準**: `SEEK_SET`（先頭）、`SEEK_CUR`（今の位置）、`SEEK_END`（終わり）
- **注意**: テキストモードで動かせるのは、`offset` が 0 のときか、`ftell` で得た位置を `SEEK_SET` で指定するときだけ。

```c
FILE *fp = fopen("demo.bin", "wb+");
fputs("ABCDEFG", fp);
if (fseek(fp, 2, SEEK_SET) == 0) {     // 先頭から2バイト進んだところ
    printf("%c\n", fgetc(fp));         // => C
}
fclose(fp);
```

### ftell

今の位置を調べる。

- **書式**: `long ftell(FILE *stream);`
- **戻り値**: 今の位置。バイナリモードでは先頭からのバイト数。失敗すると `-1L`。
- **注意**: 戻り値は `long`。Windows の `long` は 32 ビットなので、2GB 以上のファイルは扱えない。

```c
FILE *fp = fopen("demo.bin", "wb+");
fputs("ABCDEFG", fp);
fseek(fp, 0, SEEK_END);
printf("%ld バイト\n", ftell(fp));     // => 7 バイト
fclose(fp);
```

### rewind

位置を先頭に戻す。エラーの記録も消す。

- **書式**: `void rewind(FILE *stream);`
- **戻り値**: なし。失敗を知りたいときは `fseek(fp, 0, SEEK_SET)` を使う。

```c
FILE *fp = fopen("demo.txt", "w+");
fputs("XYZ", fp);
rewind(fp);
printf("%c\n", fgetc(fp));             // => X
fclose(fp);
```

### fgetpos / fsetpos

位置を記録し、後でその位置に戻る。`fpos_t` 型を使うので、`long` に入らない位置も扱える。

- **書式**: `int fgetpos(FILE *stream, fpos_t *pos);`
- **書式**: `int fsetpos(FILE *stream, const fpos_t *pos);`
- **戻り値**: 成功すると `0`。失敗すると `0` 以外で、`errno` に値が入る。

```c
FILE *fp = fopen("demo.bin", "wb+");
fputs("ABCDEFG", fp);
rewind(fp);
fgetc(fp);                             // A を読む

fpos_t pos;
fgetpos(fp, &pos);                     // B の手前を記録
printf("%c", fgetc(fp));
printf("%c", fgetc(fp));
fsetpos(fp, &pos);                     // 記録した位置に戻る
printf("%c\n", fgetc(fp));             // => BCB
fclose(fp);
```

## 12.6 stdio.h — 終わりとエラーの確認

### feof

ファイルの終わりに達したかを調べる。

- **書式**: `int feof(FILE *stream);`
- **戻り値**: 終わりに達していれば `0` 以外。そうでなければ `0`。
- **注意**: **読み込みに失敗した後で**初めて真になる。`while (!feof(fp))` と書くと、最後に1回余分に処理してしまう。

```c
FILE *fp = fopen("demo.txt", "w");
fputs("a\nb\n", fp);
fclose(fp);

fp = fopen("demo.txt", "r");
char line[16];
while (fgets(line, sizeof line, fp) != NULL) {   // 繰り返しの条件は読み込みの戻り値
    printf("%s", line);
}
// => a
// => b
if (feof(fp)) {                                  // 終わった理由を後から調べる
    puts("最後まで読んだ");                      // => 最後まで読んだ
}
fclose(fp);
```

### ferror

読み書きのエラーが起きたかを調べる。

- **書式**: `int ferror(FILE *stream);`
- **戻り値**: エラーが起きていれば `0` 以外。そうでなければ `0`。

```c
FILE *fp = fopen("demo.txt", "w");     // 書き込み専用で開く
fgetc(fp);                             // 読もうとするとエラーになる（多くの環境）
if (ferror(fp)) {
    puts("読み込みエラー");            // => 読み込みエラー
}
fclose(fp);
```

### clearerr

終わりとエラーの記録を消す。

- **書式**: `void clearerr(FILE *stream);`
- **戻り値**: なし

```c
FILE *fp = fopen("demo.txt", "w");
fgetc(fp);                             // エラーを起こす
clearerr(fp);
printf("%d\n", ferror(fp));            // => 0
fclose(fp);
```

### perror

直前のエラーの理由を、エラー出力（`stderr`）に表示する。

- **書式**: `void perror(const char *s);`
- **戻り値**: なし
- **注意**: `errno` の値を使うので、失敗した関数のすぐ後に呼ぶ。

```c
FILE *fp = fopen("no_such_file.txt", "r");
if (fp == NULL) {
    perror("no_such_file.txt");        // no_such_file.txt: No such file or directory
}
```

## 12.7 string.h — 長さ・コピー・連結

```c
#include <string.h>
```

### strlen

文字列の長さを調べる。

- **書式**: `size_t strlen(const char *s);`
- **戻り値**: `'\0'` より前のバイト数。
- **注意**: 日本語は1文字が複数バイトになるので、文字数とは一致しない。

```c
printf("%zu\n", strlen("hello"));      // => 5
printf("%zu\n", strlen("あ"));         // => 3（UTF-8 の場合）
```

### strcpy

文字列をコピーする。大きさは確認しない。

- **書式**: `char *strcpy(char *s1, const char *s2);`
- **戻り値**: コピー先の `s1`。
- **注意**: コピー先が小さいと**バッファオーバーフロー**になる。長さがわからない文字列には [`snprintf`](#snprintf) を使う。

```c
char buf[16];
strcpy(buf, "hello");                  // 16 バイトに収まるとわかっている場合だけ
printf("%s\n", buf);                   // => hello

const char *input = "とても長いかもしれない文字列";
snprintf(buf, sizeof buf, "%s", input);   // 収まらない分は切り捨てられる
```

### strncpy

最大 `n` バイトをコピーする。

- **書式**: `char *strncpy(char *s1, const char *s2, size_t n);`
- **戻り値**: コピー先の `s1`。
- **注意**: 元の文字列が `n` バイト以上あると、**`'\0'` が付かない**。短いときは、残りが `'\0'` で埋まる。

```c
char buf[4];
strncpy(buf, "abcdef", sizeof buf - 1);
buf[sizeof buf - 1] = '\0';            // 自分で終わりを付ける
printf("%s\n", buf);                   // => abc
```

### strcat

文字列の後ろに別の文字列をつなぐ。大きさは確認しない。

- **書式**: `char *strcat(char *s1, const char *s2);`
- **戻り値**: つないだ先の `s1`。
- **注意**: `s1` の配列には、つないだ後の長さと `'\0'` が入る大きさが必要。

```c
char buf[16] = "abc";
strcat(buf, "def");
printf("%s\n", buf);                   // => abcdef
```

### strncat

最大 `n` バイトをつなぐ。

- **書式**: `char *strncat(char *s1, const char *s2, size_t n);`
- **戻り値**: つないだ先の `s1`。
- **注意**: `n` は配列の大きさではなく、**つなぐバイト数の上限**。さらに `'\0'` が1バイト付くので、空きから 1 を引いて渡す。

```c
char buf[8] = "abc";
strncat(buf, "defghijk", sizeof buf - strlen(buf) - 1);
printf("%s\n", buf);                   // => abcdefg
```

## 12.8 string.h — 比較

### strcmp

文字列を比べる。

- **書式**: `int strcmp(const char *s1, const char *s2);`
- **戻り値**: 同じなら `0`。`s1` が辞書順で前なら負、後ろなら正の値。
- **注意**: 負と正の値が `-1` と `1` とは限らない。`== 0`・`< 0`・`> 0` で判定する。

```c
if (strcmp("abc", "abc") == 0) {
    puts("同じ");                      // => 同じ
}
printf("%d\n", strcmp("apple", "banana") < 0);   // => 1
```

### strncmp

先頭の最大 `n` バイトを比べる。

- **書式**: `int strncmp(const char *s1, const char *s2, size_t n);`
- **戻り値**: `strcmp` と同じ。

```c
const char *url = "https://example.com";
if (strncmp(url, "https://", 8) == 0) {
    puts("HTTPS で始まる");            // => HTTPS で始まる
}
```

### strcoll

地域の設定（ロケール）の並び順で比べる。

- **書式**: `int strcoll(const char *s1, const char *s2);`
- **戻り値**: `strcmp` と同じく、`0`・負・正。
- **注意**: 並び順は `setlocale` の `LC_COLLATE` で変わる。何も設定しないときは `strcmp` と同じ。

```c
printf("%d\n", strcoll("abc", "abd") < 0);       // => 1
```

### strxfrm

文字列を、`strcmp` で比べると `strcoll` と同じ結果になる形に変換する。同じ文字列を何度も比べるときに使う。

- **書式**: `size_t strxfrm(char *s1, const char *s2, size_t n);`
- **戻り値**: 変換後の長さ（`'\0'` を除く）。`n` 以上なら、`s1` の中身は使えない。

```c
size_t need = strxfrm(NULL, "abc", 0);           // 必要な長さだけを調べる
char buf[64];
if (need < sizeof buf) {
    strxfrm(buf, "abc", sizeof buf);
    printf("%s\n", buf);               // => abc（ロケールを設定していない場合）
}
```

## 12.9 string.h — 検索・分割

### strchr

文字が最初に出てくる位置を探す。

- **書式**: `char *strchr(const char *s, int c);`
- **戻り値**: 見つかった位置のポインタ。なければ `NULL`。

```c
const char *s = "user@example.com";
const char *p = strchr(s, '@');
if (p != NULL) {
    printf("%s\n", p + 1);             // => example.com
    printf("%td\n", p - s);            // => 4
}
```

### strrchr

文字が最後に出てくる位置を探す。

- **書式**: `char *strrchr(const char *s, int c);`
- **戻り値**: 見つかった位置のポインタ。なければ `NULL`。

```c
const char *dot = strrchr("backup.tar.gz", '.');
printf("%s\n", dot);                   // => .gz
```

### strstr

文字列の中から、別の文字列を探す。

- **書式**: `char *strstr(const char *s1, const char *s2);`
- **戻り値**: 最初に見つかった位置のポインタ。なければ `NULL`。`s2` が空文字列なら `s1`。

```c
const char *log = "2026-05-09 ERROR disk full";
const char *p = strstr(log, "ERROR");
if (p != NULL) {
    printf("%s\n", p);                 // => ERROR disk full
}
printf("%s\n", strstr(log, "WARN") == NULL ? "なし" : "あり");   // => なし
```

### strpbrk

指定した文字の**どれか**が最初に出てくる位置を探す。

- **書式**: `char *strpbrk(const char *s1, const char *s2);`
- **戻り値**: 見つかった位置のポインタ。なければ `NULL`。

```c
const char *p = strpbrk("key=value;", "=;");
printf("%s\n", p);                     // => =value;
```

### strspn

先頭から、指定した文字**だけ**が続く長さを調べる。

- **書式**: `size_t strspn(const char *s1, const char *s2);`
- **戻り値**: 続いた長さ（バイト数）。

```c
printf("%zu\n", strspn("2026abc", "0123456789"));   // => 4
```

### strcspn

先頭から、指定した文字が**出てくるまで**の長さを調べる。

- **書式**: `size_t strcspn(const char *s1, const char *s2);`
- **戻り値**: 出てくるまでの長さ。出てこなければ文字列全体の長さ。

```c
char line[] = "hello\n";
line[strcspn(line, "\n")] = '\0';      // 改行を取る定番の書き方
printf("[%s]\n", line);                // => [hello]
```

### strtok

文字列を区切り文字で分ける。

- **書式**: `char *strtok(char *s1, const char *s2);`
- **戻り値**: 切り出した部分のポインタ。もうなければ `NULL`。
- **注意**: 1回目は文字列を、2回目からは `NULL` を渡す。**元の文字列を書き換える**ので、文字列リテラルには使えない。続いた区切り文字は1つとして扱うので、空の項目は取り出せない。

```c
char csv[] = "red,green,,blue";
for (char *t = strtok(csv, ","); t != NULL; t = strtok(NULL, ",")) {
    printf("%s\n", t);
}
// => red
// => green
// => blue
```

## 12.10 string.h — メモリの操作

文字列ではなく、指定したバイト数だけを扱います。`'\0'` では止まりません。

### memcpy

メモリの内容をコピーする。

- **書式**: `void *memcpy(void *s1, const void *s2, size_t n);`
- **戻り値**: コピー先の `s1`。
- **注意**: コピー元とコピー先が重なっているときは使えない。[`memmove`](#memmove) を使う。

```c
int src[3] = {1, 2, 3}, dst[3];
memcpy(dst, src, sizeof src);          // 個数ではなくバイト数を渡す
printf("%d %d %d\n", dst[0], dst[1], dst[2]);   // => 1 2 3
```

### memmove

重なっていてもよいコピー。

- **書式**: `void *memmove(void *s1, const void *s2, size_t n);`
- **戻り値**: コピー先の `s1`。

```c
int a[5] = {1, 2, 3, 4, 5};
memmove(&a[1], &a[0], 4 * sizeof a[0]);   // 1つずつ後ろへずらす
a[0] = 0;
printf("%d %d %d %d %d\n", a[0], a[1], a[2], a[3], a[4]);   // => 0 1 2 3 4
```

### memset

メモリを同じバイトの値で埋める。

- **書式**: `void *memset(void *s, int c, size_t n);`
- **戻り値**: `s`。
- **注意**: **1バイトずつ**埋める。`int` の配列に `memset(a, 1, sizeof a)` としても、各要素は 1 にならない。

```c
char line[11];
memset(line, '-', 10);
line[10] = '\0';
printf("%s\n", line);                  // => ----------

int a[3];
memset(a, 0, sizeof a);                // 0 で埋めるのは int の配列でもよい
printf("%d %d %d\n", a[0], a[1], a[2]);   // => 0 0 0
```

> パスワードなどを消す目的の `memset` は、後で使われない領域だとコンパイラに省かれることがあります。C23 には、省かれない `memset_explicit` が加わりました。

### memcmp

メモリの内容を比べる。

- **書式**: `int memcmp(const void *s1, const void *s2, size_t n);`
- **戻り値**: 同じなら `0`。違えば、最初に違ったバイトの大小に応じて負か正の値。
- **注意**: 構造体の比較には使わない。メンバの間のすき間（パディング）の値が違うことがある。

```c
int a[3] = {1, 2, 3}, b[3] = {1, 2, 3};
printf("%s\n", memcmp(a, b, sizeof a) == 0 ? "同じ" : "違う");   // => 同じ
```

### memchr

メモリの中から、指定したバイトを探す。

- **書式**: `void *memchr(const void *s, int c, size_t n);`
- **戻り値**: 見つかった位置のポインタ。なければ `NULL`。

```c
const char data[] = {'A', '\0', 'B', 'C'};       // 途中に '\0' があっても探せる
const char *p = memchr(data, 'B', sizeof data);
if (p != NULL) {
    printf("%td\n", p - data);         // => 2
}
```

### strerror

エラー番号を説明の文に変える。

- **書式**: `char *strerror(int errnum);`
- **戻り値**: 説明の文字列。書き換えてはいけない。次の呼び出しで内容が変わることがある。

```c
#include <stdio.h>
#include <string.h>
#include <errno.h>

int main(void)
{
    FILE *fp = fopen("no_such_file.txt", "r");
    if (fp == NULL) {
        printf("%s\n", strerror(errno));   // => No such file or directory（文は処理系で違う）
    }
    return 0;
}
```

## 12.11 ctype.h — 文字の種類を調べる・変える

```c
#include <ctype.h>
```

どの関数も引数は `int` です。`char` の変数を渡すときは **`(unsigned char)` でキャスト**します。負の値（`EOF` を除く）を渡したときの動作は決まっていません（未定義）。

調べる関数の戻り値は、当てはまれば **`0` 以外**、当てはまらなければ `0` です。`1` とは限らないので、`== 1` で比べてはいけません。

### 調べる関数の一覧

表の「当てはまる文字」は、地域の設定をしていない状態（`"C"` ロケール）のものです。

| 関数 | 当てはまる文字 | 当てはまる例 |
|------|----------------|--------------|
| `isalpha(c)` | 英字 | `'a'` `'Z'` |
| `isdigit(c)` | 数字 `0`〜`9` | `'7'` |
| `isalnum(c)` | 英字と数字 | `'a'` `'7'` |
| `isupper(c)` | 大文字 | `'A'` |
| `islower(c)` | 小文字 | `'a'` |
| `isxdigit(c)` | 16進数に使う文字 | `'f'` `'9'` |
| `isspace(c)` | 空白（スペース、`\t` `\n` `\v` `\f` `\r`） | `' '` `'\n'` |
| `isblank(c)` | 行の中の区切り（スペースと `\t`）（C99） | `' '` `'\t'` |
| `ispunct(c)` | 記号（空白と英数字を除く、表示できる文字） | `'!'` `','` |
| `isprint(c)` | 表示できる文字（スペースを含む） | `'a'` `' '` |
| `isgraph(c)` | 表示できる文字（スペースを除く） | `'a'` `'!'` |
| `iscntrl(c)` | 制御文字 | `'\n'` `'\0'` |

### isalpha / isdigit / isalnum / isupper / islower / isxdigit / isspace / isblank / ispunct / isprint / isgraph / iscntrl

- **書式**: `int isdigit(int c);`（ほかも同じ形）
- **戻り値**: 当てはまれば `0` 以外、当てはまらなければ `0`。

```c
const char *s = "Ab 7,f\n";
int alpha = 0, digit = 0, space = 0, punct = 0;
for (const char *p = s; *p != '\0'; p++) {
    unsigned char c = (unsigned char)*p;   // 先に変換しておく
    if (isalpha(c)) alpha++;
    if (isdigit(c)) digit++;
    if (isspace(c)) space++;
    if (ispunct(c)) punct++;
}
printf("英字%d 数字%d 空白%d 記号%d\n", alpha, digit, space, punct);   // => 英字3 数字1 空白2 記号1

printf("%d%d%d%d\n", isalnum('_') != 0, isupper('A') != 0, islower('A') != 0, isxdigit('g') != 0);   // => 0100
printf("%d%d%d%d\n", isblank('\n') != 0, isprint(' ') != 0, isgraph(' ') != 0, iscntrl('\n') != 0);  // => 0101
```

### toupper / tolower

大文字・小文字に変える。

- **書式**: `int toupper(int c);`
- **書式**: `int tolower(int c);`
- **戻り値**: 変えた文字。対応する文字がなければ、渡した文字のまま。

```c
char s[] = "Hello, C17";
for (char *p = s; *p != '\0'; p++) {
    *p = (char)toupper((unsigned char)*p);
}
printf("%s\n", s);                     // => HELLO, C17
printf("%c\n", tolower('Q'));          // => q
```

## 参考資料

- [N1570（C11 の規格の草案）](https://port70.net/~nsz/c/c11/n1570.html)：7.4 文字、7.21 入出力、7.24 文字列
- [cppreference: File input/output](https://en.cppreference.com/w/c/io.html)
- [cppreference: Null-terminated byte strings](https://en.cppreference.com/w/c/string/byte.html)
- [SEI CERT C Coding Standard](https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard)

---

[← 前: 標準ライブラリ関数一覧とヘッダ](11-stdlib-list.md) | [目次](../index.md) | [C++ 1. 基本 →](../cpp/01-basics.md)
