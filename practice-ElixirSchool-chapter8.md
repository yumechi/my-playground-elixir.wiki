# 8.Modules を読んで

1つのファイル、1つのスコープで対応するのは大変。なので、分けるための仕組みを知りましょう。

- Modules
    - Module Attributes
- Structs
- Composition
    - alias
    - import
        - Filtering
    - require
    - use

- Modulesはnamespaceでメソッドを管理することを可能にする。
- メソッドでやったけど、名前付き関数やプライベート関数が実現可能（省略）
- 名前空間をネストさせることも可能
- `defmodule Lovelive.Makichan do` みたいな感じ
- Modules Attributesとは定数である
    - 3つだけすでに予約されている定数がある。
    - moduledoc, doc, behaviour の3つ

```elixir
iex(1)> defmodule Example do
...(1)>   @greeting "Hello"
...(1)> 
...(1)>   def greeting(name) do
...(1)>     ~s(#{@greeting} #{name}.)
...(1)>   end
...(1)> end
{:module, Example,
 <<70, 79, 82, 49, 0, 0, 5, 212, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 152, 
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:greeting, 1}}
iex(2)> Example.greeting "矢澤にこ"
"Hello 矢澤にこ."

```

- ここでしれっと新しい書き方、`~s`が出ている
- 調べてみた所、Sigilsと言うものらしい。
    - 公式ドキュメント：https://elixir-lang.org/getting-started/sigils.html


-------------------

英単語ゾーン
- unruly：手に負えない
- sigil：印、魔術で使う図形、記号、紋章
