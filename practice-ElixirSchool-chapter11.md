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

- Documenting Modulesとはモジュール用のドキュメント
- `defmodule` の **直下** に書きます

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

- Documenting Functionsとは関数につけるためのドキュメント
- `@doc` を関数の **直前** につける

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

- ExDocとはElixir公式のgithubで開発されている、HTMLを取り扱うオンラインドキュメントのツールである。
- 実際に試す。MixProjectを作る（おなじみの `mix new [project_name]` を使えば良い）
- libの中にgretter.exを入れて、 `iex -S mix` をスタート
- Documenting Functionsでやったような表示を `h Greeter.hello` でできる

```
iex(1)> h Greeter.hello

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

- ExDocを使うためには、mix.exsに手を入れる必要がある。earmark, ex_docを含める
- `only: dev:` のキーワード指定により、本番環境にパッケージをダウンロード、インストールすることを防ぐことができる
- EarmarkはMarkdownパーサーで `@moduledoc`, `@doc` をHTMLで綺麗に表示するために使える。（実は指定を強制されているわけではない）
- PanDoc, Hoedown, Cmarkも使うことができる（若干設定変更が必要）

- Generating Documentation（ドキュメントを作る）
- `mix deps.get` のあと、 `mix docs` ですぐに完成する
- Earmarkのお陰で綺麗に表示されている

- Best practice
- 多くの言語と同じ書き方で問題ない。The Elixir Style Guideを詳しくは見ること。
- ココではいくつかのルールを・・・
- moduleには必ずdocumentをつける。つけない場合はfalseを指定する。
- 関数については `hello/1` のようにかく
- moduledoc以下は一行開ける
- 関数内でmarkdownを使う。IExやExDocを使う際に見やすい。
- コード例を入れておく。 `ExUnit.DocTest` を用いてテストを自動生成できる

```elixir
defmodule Hello do
    @moduledoc false

    defmodule h do
        IO.gets "hello"
    end
end
```


## 英単語リスト
- obvious: 明らかに
- abuse: 乱用する、乱用、悪用、酷使
- moderation: 明らかに

