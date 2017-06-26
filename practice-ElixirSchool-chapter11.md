# 11.Documentationを読んで

JavaDocとかPyDocのようなものをElixirでもつけることができる

- Annotation（アノテーション）は3種類の付け方がある
    - Inline Documentation
    - Documenting Modules
    - Documenting Functions
- Inline Documentationは1行で書ける
- `#`マークを使う。乱用に注意。

```elixir
# コンソールに「こんにちは」と表示します
IO.puts "こんにちは"
```

- Documenting Modulesとはモジュール用のドキュメントです
- `defmodule` の**直下**に書きます

```elixir
defmodule Greeter do
    @moduledoc """
        このメソッドは人間に挨拶する `hello/1` メソッドを用意してあります
    """

    def hello(name) do
        # こんにちは「nameさん」を返します
        "こんにちは「" <> name <> "」さん！"
    end
end

iex(2)> Greeter.hello("yumechiさん@はたらかない")
"こんにちは「yumechiさん@はたらかない」さん！"
```

- iex からロードして`h`コマンドで説明が見られます
- **なぜか私の環境だと1度コンパイルしないと動かなかったんだけどなぜ？？？**

```elixir
iex(1)> c("greeter.ex")
warning: redefining module Greeter (current version loaded from Elixir.Greeter.beam)
  greeter.ex:1

[Greeter]
iex(2)> h Greeter

                                    Greeter                                     

    このメソッドは人間に挨拶する `hello/1` メソッドを用意してあります
```

- Documenting Functionsとは関数につけるためのコメントである
- `@doc` を関数の**直前**につける

```
iex(1)> c("Greeter.ex")
warning: redefining module Greeter (current version loaded from Elixir.Greeter.beam)
  Greeter.ex:1

[Greeter]
iex(2)> h Greeter.hello

                                def hello(name)                                 

挨拶のメッセージを表示します

## パラメーター

  • name: 人間の名前です

## Examples

    iex> Greeter.hello("yumechi")
    "こんにちは、「yumechi」さん！"
    
    iex> Greeter.hello("ぽめち")
    "こんにちは、「ぽめち」さん！"
```

- Elixirのエコシステムによりterminal上でのMarkdownレンダリングやHTML生成が可能なようである…

- `@spec` というアノテーションがある。コードの静的解析にて用いる。
- `Specifications and types` で詳しく学ぶ。


## 英単語リスト
- obvious: 明らかに
- abuse: 乱用する、乱用、悪用、酷使
- moderation: 明らかに

