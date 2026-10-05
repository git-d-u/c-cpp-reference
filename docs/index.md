# C / C++ 基本リファレンス

C言語とC++の基本的な文法・標準ライブラリをまとめたリファレンスです。
スマホでも読みやすいよう、検索・ダークモード・コードのコピーに対応しています。

> 対象規格: C は **C11/C17** を基準、C++ は **C++17** を基準とし、C++20 以降の機能には注記を付けています。

## C言語

<div class="grid cards" markdown>

-   **[1. 基本文法とデータ型](c/01-basics.md)**

    ---

    プログラム構造、型、変数、定数、演算子

-   **[2. 制御構文](c/02-control-flow.md)**

    ---

    if / switch / for / while / do-while / break / continue / goto

-   **[3. 関数](c/03-functions.md)**

    ---

    宣言と定義、引数渡し、再帰、static、可変長引数

-   **[4. 配列・ポインタ・文字列](c/04-pointers-arrays.md)**

    ---

    配列、ポインタ演算、文字列、関数ポインタ

-   **[5. 構造体・共用体・列挙型](c/05-structs.md)**

    ---

    struct / union / enum / typedef

-   **[6. 動的メモリ管理](c/06-memory.md)**

    ---

    malloc / calloc / realloc / free、記憶域期間

-   **[7. 標準ライブラリ](c/07-stdlib.md)**

    ---

    stdio.h / string.h / stdlib.h / math.h / ctype.h ほか

-   **[8. プリプロセッサ](c/08-preprocessor.md)**

    ---

    #include / #define / 条件コンパイル / マクロ

</div>

## C++

<div class="grid cards" markdown>

-   **[1. C++の基本（Cとの違い）](cpp/01-basics.md)**

    ---

    iostream、名前空間、参照、オーバーロード、bool、string

-   **[2. クラスとオブジェクト指向](cpp/02-classes.md)**

    ---

    クラス、コンストラクタ、継承、仮想関数、演算子オーバーロード

-   **[3. テンプレート](cpp/03-templates.md)**

    ---

    関数テンプレート、クラステンプレート、特殊化、可変引数

-   **[4. STL コンテナ](cpp/04-stl-containers.md)**

    ---

    vector / map / set / unordered_map / deque / array ほか

-   **[5. STL アルゴリズムとイテレータ](cpp/05-stl-algorithms.md)**

    ---

    sort / find / transform / accumulate ほか

-   **[6. メモリ管理とスマートポインタ](cpp/06-memory.md)**

    ---

    new/delete、RAII、unique_ptr / shared_ptr / weak_ptr

-   **[7. モダンC++](cpp/07-modern-cpp.md)**

    ---

    auto、ラムダ、範囲for、ムーブ、constexpr、optional ほか

-   **[8. 例外処理](cpp/08-exceptions.md)**

    ---

    try / catch / throw、標準例外、noexcept

</div>

## 付録

<div class="grid cards" markdown>

-   **[C と C++ の主な違い早見表](appendix/c-vs-cpp.md)**

    ---

    同じ処理を C と C++ で書き比べ

-   **[コンパイルとビルドの基本](appendix/build.md)**

    ---

    GCC / MSVC / CMake / Make

</div>

## 参考資料（一次情報）

- [cppreference.com](https://en.cppreference.com/) — C / C++ 標準の網羅的なリファレンス（[日本語版](https://ja.cppreference.com/)）
- [cpprefjp](https://cpprefjp.github.io/) — 日本語の C++ リファレンス
- [ISO C++ 委員会 (WG21)](https://isocpp.org/std/the-standard) — C++ 規格
- [ISO C 委員会 (WG14)](https://www.open-std.org/jtc1/sc22/wg14/) — C 規格
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — モダンC++のガイドライン

## 表記について

- コード例は、特記がない限り単体でコンパイル可能な形、または関数内の断片として記載しています。
- `// => 値` は、その行の結果（出力や評価値）を示します。
- 「未定義動作 (UB: Undefined Behavior)」は規格上動作が保証されないことを表します。
