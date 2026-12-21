# C言語 3. 関数

[← 前: 制御構文](02-control-flow.md) | [目次](../index.md) | [次: 配列・文字列 →](04-arrays-strings.md)

---

## 3.1 宣言（プロトタイプ）と定義

```c
#include <stdio.h>

int add(int a, int b);        // プロトタイプ宣言

int main(void)
{
    printf("%d\n", add(2, 3)); // => 5
    return 0;
}

int add(int a, int b)         // 定義
{
    return a + b;
}
```

- 呼び出しより前に宣言が必要。通常はヘッダファイル (`.h`) に宣言を書く。
- 引数なしは `void` と明示する: `int f(void);`
  （C17 以前で `int f();` と書くと「引数の情報なし」の意味になる。C23 では `()` も引数なしの意味になった）
- 戻り値がない場合は `void`。

## 3.2 引数の渡し方（値渡し）

C の引数は**すべて値渡し**（コピーが渡される）。呼び出し元の変数を変更したい場合はポインタを渡す。

```c
void swap(int *a, int *b)
{
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int x = 1, y = 2;
swap(&x, &y);   // x = 2, y = 1
```

ポインタの仕組みと、関数でポインタを扱うときの注意は [5章 ポインタ](05-pointers.md#57-関数でポインタを扱うときの注意) を参照。

### 配列を渡す

配列は先頭要素へのポインタとして渡される（要素数は伝わらない）。

```c
int sum(const int arr[], size_t n)   // int *arr と同じ意味
{
    int s = 0;
    for (size_t i = 0; i < n; i++) s += arr[i];
    return s;
}

int data[] = {1, 2, 3};
sum(data, sizeof(data) / sizeof(data[0]));  // => 6
```

## 3.3 再帰

関数の中から自分自身を呼び出すことを**再帰**といいます。再帰する関数には、次の 2 つが必ず必要です。

- **終了条件**：これ以上呼び出さずに値を返す場合
- **再帰呼び出し**：問題を少し小さくして自分を呼ぶ部分。呼ぶたびに終了条件へ近づく必要がある

```c
unsigned long factorial(unsigned int n)
{
    if (n <= 1)                     // 終了条件
        return 1;
    return n * factorial(n - 1);    // 再帰呼び出し（n を 1 つ小さくする）
}

factorial(3);   // => 6
```

### 呼び出しと戻りの流れ

`factorial(3)` は、`factorial(1)` まで呼び出しを重ねたあと、逆の順に値を返しながら計算を終えます。

```
factorial(3)
|-- needs 3 * factorial(2)
|       |-- needs 2 * factorial(1)
|       |       `-- n <= 1 : return 1
|       `-- return 2 * 1 = 2
`-- return 3 * 2 = 6
```

### 呼び出しスタック

一般的な実装では、関数を呼ぶたびに**スタック**と呼ばれるメモリ領域に、その呼び出し専用の場所（スタックフレーム）が積まれます。引数 `n` やローカル変数、戻り先の情報はここに置かれます。同じ関数でも、呼び出しごとに別の `n` を持ちます。

```
 (1) call factorial(3)   (2) deepest point         (3) after returns

                          +-------------------+
                          | factorial  n = 1  | <- returns 1
                          +-------------------+
                          | factorial  n = 2  |
 +-------------------+    +-------------------+
 | factorial  n = 3  |    | factorial  n = 3  |
 +-------------------+    +-------------------+    +-------------------+
 | main              |    | main              |    | main              |
 +-------------------+    +-------------------+    +-------------------+
                                                     factorial(3) = 6
```

- (2) の時点では、`n = 3` と `n = 2` の呼び出しは「下の呼び出しの結果待ち」で止まっている。
- いちばん上の呼び出しが戻るとそのフレームは取り除かれ、1 つ下の呼び出しが計算を続ける。

### 再帰の注意点

| 注意点 | 内容 |
|--------|------|
| 終了条件の書き忘れ | 呼び出しが止まらず、スタックを使い切って異常終了する（スタックオーバーフロー） |
| 深すぎる再帰 | 終了条件が正しくても、呼び出しが深すぎるとスタックが足りなくなる。スタックの大きさは環境で決まり、増やせないことも多い |
| 末尾呼び出しの最適化 | C の規格は、再帰をループに変える最適化を保証していない。コンパイラや最適化オプション次第なので、深くなる処理はループで書く |
| 結果のオーバーフロー | 階乗はすぐ大きくなる。`unsigned long` が 32 ビットの環境（Windows など）では `13!` で、64 ビットの環境でも `21!` で範囲を超える |

階乗をループで書いた例です。

```c
unsigned long factorial_loop(unsigned int n)
{
    unsigned long r = 1;
    for (unsigned int i = 2; i <= n; i++)
        r *= i;
    return r;
}
```

### 同じ計算の繰り返しに注意（フィボナッチ数）

定義をそのまま再帰で書くと、同じ値を何度も計算してしまう場合があります。

```c
unsigned long fib(unsigned int n)
{
    if (n < 2)
        return n;                       // fib(0) = 0, fib(1) = 1
    return fib(n - 1) + fib(n - 2);
}
```

`fib(4)` の呼び出しを木の形で描くと、次のようになります。

```
                    fib(4)
                 /          \
            fib(3)            fib(2)   <- same as left
           /      \           /    \
       fib(2)    fib(1)   fib(1)  fib(0)
       /    \
   fib(1)  fib(0)
```

- `fib(2)` が 2 回、`fib(1)` が 3 回計算されている。`fib(4)` だけで呼び出しは合計 9 回。
- `n` が 1 増えるごとに呼び出し回数はおよそ 1.6 倍になり、`n` が大きいと現実的な時間で終わらない。

ループで書けば、`n` 回の計算で済みます。

```c
unsigned long fib_loop(unsigned int n)
{
    unsigned long a = 0, b = 1;     // fib(0), fib(1)
    for (unsigned int i = 0; i < n; i++) {
        unsigned long t = a + b;
        a = b;
        b = t;
    }
    return a;                        // fib(n)
}
```

### 再帰が向いている処理

| 処理 | 理由 |
|------|------|
| 木構造をたどる（二分木、ディレクトリの中身） | 「子も同じ形の木」なので、同じ関数で処理できる |
| 分割統治（クイックソート、マージソート） | 分けた部分に同じ処理を呼ぶ。半分ずつに分けるマージソートなら深さは要素数の対数程度で済む（クイックソートは最悪の場合、要素数に比例する深さになる） |
| 構文解析（式の計算など） | 式の中に式が入れ子になる構造をそのまま書ける |

一直線に繰り返すだけの処理（階乗、合計など）は、ループのほうが速く、スタックも消費しません。

## 3.4 static とスコープ

```c
// ファイルスコープの static: 他のファイルから見えない（内部結合）
static int counter = 0;
static void helper(void) { /* ... */ }

int next_id(void)
{
    static int id = 0;   // 関数内 static: 呼び出し間で値が保持される
    return ++id;
}
// next_id() => 1, 2, 3, ...
```

| 記述場所 | `static` の意味 |
|----------|-----------------|
| 関数内の変数 | 静的記憶域期間（プログラム終了まで存続、初期化は1回） |
| ファイルスコープの変数・関数 | 内部結合（そのファイル内でのみ参照可能） |

### extern

```c
// a.c
int global_value = 42;     // 定義

// b.c
extern int global_value;   // 宣言のみ（他ファイルの定義を参照）
```

## 3.5 inline 関数（C99）

```c
static inline int square(int x) { return x * x; }
```

- コンパイラへのインライン展開のヒント。展開されるかはコンパイラ次第。

## 3.6 可変長引数（`<stdarg.h>`）

```c
#include <stdarg.h>

int sum_n(int count, ...)
{
    va_list ap;
    va_start(ap, count);          // 最後の固定引数を指定
    int s = 0;
    for (int i = 0; i < count; i++)
        s += va_arg(ap, int);     // 型を指定して取り出す
    va_end(ap);
    return s;
}

sum_n(3, 10, 20, 30);  // => 60
```

- `char` / `short` は `int` に、`float` は `double` に昇格されて渡されるため、`va_arg` ではそれらの昇格後の型を指定する。

## 3.7 関数ポインタ

関数のプログラム（機械語）もメモリ上に置かれていて、アドレスを持っています。**関数ポインタ**は、その関数のアドレスを入れておく変数です。どの関数を呼ぶかを、実行中に切り替えられます。

```c
int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int (*op)(int, int) = add;   // 関数ポインタの宣言（&add と書いても同じ）
op(2, 3);                    // => 5（(*op)(2, 3) と書いても同じ）
op = mul;
op(2, 3);                    // => 6
```

```
  op = add;                          code area
  +------------+                   +------------------------------+
  |  0x401000  | ----------------> | add:  return a + b;          |  0x401000
  +------------+                   +------------------------------+
                                   | mul:  return a * b;          |  0x401020
                                   +------------------------------+
  op = mul;
  +------------+                   +------------------------------+
  |  0x401020  | ---------+        | add:  return a + b;          |  0x401000
  +------------+          |        +------------------------------+
                          +------> | mul:  return a * b;          |  0x401020
                                   +------------------------------+
```

- アドレスは説明のための架空の値。
- `op(2, 3)` は「`op` に入っているアドレスの関数を、引数 2 と 3 で呼ぶ」という意味。

### 宣言の読み方

| 宣言 | 意味 |
|------|------|
| `int (*op)(int, int)` | `op` は「`int` を 2 つ受け取り `int` を返す関数」へのポインタ |
| `int *op(int, int)` | `op` は `int *` を返す**関数**（関数ポインタではない） |
| `int (*ops[2])(int, int)` | `ops` は上の関数ポインタ 2 個の配列 |
| `int (*get_op(char c))(int, int)` | `get_op` は `char` を受け取り、上の関数ポインタを返す関数 |

- 名前から読み始め、右の `( )` `[ ]` を先に、左の `*` を後に読む。`(*op)` のかっこを外すと意味が変わる。
- 複雑になるので、`typedef` で型に名前を付けると読みやすくなる。

```c
typedef int (*BinOp)(int, int);   // BinOp = 「int 2 つを受け取り int を返す関数」へのポインタ

BinOp ops[2] = { add, mul };      // 上の表の 3 行目と同じ
BinOp get_op(char c);             // 上の表の 4 行目と同じ
```

### 関数の表（ディスパッチテーブル）

記号と関数の組を表にしておくと、`switch` を並べずに処理を選べます。

```c
#include <stdio.h>

typedef int (*BinOp)(int, int);

static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }
static int mul(int a, int b) { return a * b; }

struct entry {
    char  symbol;
    BinOp func;
};

static const struct entry table[] = {
    { '+', add },
    { '-', sub },
    { '*', mul },
};

static BinOp find_op(char c)
{
    for (size_t i = 0; i < sizeof table / sizeof table[0]; i++)
        if (table[i].symbol == c)
            return table[i].func;
    return NULL;                         // 見つからない
}

int main(void)
{
    BinOp f = find_op('*');
    if (f != NULL)                       // 呼ぶ前に NULL を確認する
        printf("%d\n", f(6, 7));         // => 42
    return 0;
}
```

```
  table[]
  +--------+-----------+
  |  '+'   |     o-----+------>  add
  +--------+-----------+
  |  '-'   |     o-----+------>  sub
  +--------+-----------+
  |  '*'   |     o-----+------>  mul    <- find_op('*') returns this
  +--------+-----------+
```

処理を増やすときは、関数を書いて表に 1 行足すだけで済みます。

### コールバック（qsort）

関数ポインタを引数として渡し、受け取った側に呼んでもらう使い方を**コールバック**といいます。標準ライブラリの `qsort` は、並べ替えの途中で「2 つの要素のどちらが前か」を、渡された比較関数に問い合わせます。

```c
#include <stdio.h>
#include <stdlib.h>

// qsort から呼ばれる比較関数
// 戻り値: a が前なら負、同じなら 0、a が後ろなら正
static int cmp_int(const void *a, const void *b)
{
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);    // x - y と書くとオーバーフローする場合がある
}

int main(void)
{
    int data[] = { 5, 2, 9, 1 };
    size_t n = sizeof data / sizeof data[0];

    qsort(data, n, sizeof data[0], cmp_int);   // 関数名を渡す（呼ぶのは qsort）

    for (size_t i = 0; i < n; i++)
        printf("%d ", data[i]);                // => 1 2 5 9
    printf("\n");
    return 0;
}
```

```
  main                       qsort (stdlib)                  cmp_int
   |                              |                              |
   |-- qsort(data, ..., cmp_int)->|                              |
   |                              |-- cmp_int(&e1, &e2) -------->|
   |                              |<------- negative / 0 / positive
   |                              |   ... repeats as needed ...  |
   |<--------- return ------------|                              |
```

- `qsort` は要素の型を知らないので、比較関数は `const void *` で受け取り、自分で元の型に戻す。
- `qsort` の引数の詳細は [標準ライブラリ](08-stdlib.md#87-stdlibh--ユーティリティ) を参照。

### 関数ポインタの注意点

| 注意点 | 内容 |
|--------|------|
| 型を合わせる | 宣言と型が違う関数を、キャストして関数ポインタ経由で呼ぶと未定義動作。比較関数を `int cmp(const int *, const int *)` と書いてキャストで `qsort` に渡すのは誤り |
| NULL を確認する | NULL の関数ポインタを呼ぶと未定義動作。表を検索した結果などは、呼ぶ前に確認する |
| `void *` との変換 | 関数ポインタと `void *` の間の変換は C の規格では定義されていない（POSIX の `dlsym` のように、環境側で認めている場合はある） |
| 書き換えに注意 | メモリ上の関数ポインタをバッファオーバーフローなどで書き換えられると、攻撃者の指定した場所へ処理が飛ぶ。関数の表は `const` にしておく（多くの環境では読み取り専用の領域に置かれ、書き換えにくくなる）。Windows の Control Flow Guard（`/guard:cf`）など、呼び出し先を検査する仕組みもある |

---

[← 前: 制御構文](02-control-flow.md) | [目次](../index.md) | [次: 配列・文字列 →](04-arrays-strings.md)
