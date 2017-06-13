# 6.Functions を読んで

- Anonymous Functions（無名関数とかラムダ式って言われるものっぽい）
- Pattern Matching（適合する処理をかけるアレ、Haskellとかにあるやつ？）
- Named Functions（名前付き関数？ 直訳調で少し気持ちが悪い）
    - Function Naming and Arity（関数名と引数の数） 
    - Private Functions（プライベート関数）
    - Guards（ガード）
    - Default Arguments（デフォルト引数）

他の言語で聞いたことがあるものがチラホラある感じ。

- Anonymous Functions（無名関数）
- Enumとかでもチラホラ出てた

```elixir
iex(1)> sum = fn (a, b) -> a + b end
#Function<12.118419387/2 in :erl_eval.expr/5>
iex(2)> sum.(2, 2)
4
```

- 省略記法が存在する
```elixir
iex(3)> sum = &(&1 + &2)
&:erlang.+/2
iex(4)> sum.(2, 4)
6
iex(5)> Enum.any?(["foo", "bar", "hello"], fn(s) -> String.length(s) == 5 end)
true
iex(6)> Enum.any?(["foo", "bar", "hello"], &(String.length(&1) == 5)) 
true
```

- Pattern Matchingは引数の型とか見て処理を変える際に便利
```elixir
iex(7)> handle_result = fn  
...(7)>    {:ok, result} -> IO.puts "結果を受け取りました！"
...(7)>    {:error} -> "何かエラーが起きています
...(7)> "
...(7)> end
#Function<6.118419387/1 in :erl_eval.expr/5>
iex(8)> some_result = 1
1
iex(9)> handle_result.({:ok, some_result})
結果を受け取りました！
:ok
iex(10)> handle_result.({:ok, 60})         
結果を受け取りました！
:ok
iex(11)> handle_result.({:error})          
"何かエラーが起きています\n"
iex(12)> handle_result.({:hoge}) 
** (FunctionClauseError) no function clause matching in :erl_eval."-inside-an-interpreted-fun-"/1
```


- 一番最後のパターン失敗してるけど、多分elseとかアンダースコアで受け取ってやればうまくいくのかな？
- アンダースコアでうまくいきました！
```elixir
iex(13)> handle_result = fn                                  
...(13)>    {:ok, result} -> IO.puts "結果を受け取りました！"
...(13)>    {:error} -> "何かエラーが起きています"           
...(13)>    _ -> "それ以外の何かです"
...(13)> end
#Function<6.118419387/1 in :erl_eval.expr/5>
iex(14)> handle_result.({:hoge}) 
"それ以外の何かです"
```


- Named Function（名前付き関数…？）
- moduleの中に書くと名前付きの関数が生成できる
- (Java人間なので、moduleがClassに当たるようなものにしか見えないけど、アッてるのかな？）
- 短く `def hello(name), do: "Hello, " <> name` とも書ける

```elixir
iex(15)> defmodule Greeter do
...(15)>   def hello(name) do
...(15)>     "Hello, " <> name
...(15)>   end
...(15)> end
{:module, Greeter,
 <<70, 79, 82, 49, 0, 0, 5, 32, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 149,
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:hello, 1}}
iex(16)> Greeter.hello("シアンちゃん")
"Hello, シアンちゃん"
```

- 名前付き関数でもpatternが使える
```elixir
iex(1)> defmodule Length do
...(1)>   def of([]), do: 0
...(1)>   def of([ _ | tail]), do: 1 + of(tail)
...(1)> end
{:module, Length,
 <<70, 79, 82, 49, 0, 0, 4, 220, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 149, 
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:of, 1}}
iex(2)> Length.of []
0
iex(3)> Length.of [1, 2, 3, 4, 5, "ダメ押し"]
6
```

- 関数の名前(Function name)と引数の数(Arity)で呼び出しメソッドが決定する。
- 他言語でのオーバーロード機能に似ているけど、これらは別々の関数として扱われます、と記載がある。
- （他言語でのオーバーロード機能はパターンマッチのほうが近いっぽい）

```elixir
iex(6)> defmodule Greeter2 do                     
...(6)>   def hello(), do: "だれかさんこんにちはー"
...(6)>   def hello(name), do: name <> "さんこんにちはー"
...(6)>   def hello(name1, name2), do: "#{name1}さんと#{name2}さんこんにちはー"
...(6)> end
{:module, Greeter2,
 <<70, 79, 82, 49, 0, 0, 7, 112, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 246, 
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:hello, 2}}
iex(7)> Greeter2.hello
"だれかさんこんにちはー"
iex(8)> Greeter2.hello "レトリー"
"レトリーさんこんにちはー"
iex(9)> Greeter2.hello "レトリー", "モア"
"レトリーさんとモアさんこんにちはー"
```

- `defp` で宣言するとprivateメソッドになる。
```elixir
iex(10)> defmodule Greeter do                             
...(10)>   def hello(name), do: "ウェルカムようこそ#{name}"
...(10)>   defp phrase, do: "じゃぱりぱーく"               
...(10)> end                                               
warning: function phrase/0 is unused
  iex:12

{:module, Greeter,
 <<70, 79, 82, 49, 0, 0, 5, 248, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 149, 
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:phrase, 0}}
iex(11)> Greeter.phrase
** (UndefinedFunctionError) function Greeter.phrase/0 is undefined or private
    Greeter.phrase()
```

- 変数の型を見て処理を変える方法はもう1つあるみたい。それがこのガード。
```elixir
iex(11)> defmodule Greeter do
...(11)>   def hello(names) when is_list(names) do
...(11)>     names 
...(11)>     |> Enum.join(", ")
...(11)>     |> hello
...(11)>   end
...(11)> 
...(11)>   def hello(name) when is_binary(name) do
...(11)>     phrase() <> name
...(11)>   end
...(11)> 
...(11)>   defp phrase, do: "ようこそ, "
...(11)> end
warning: redefining module Greeter (current version defined in memory)
  iex:11

{:module, Greeter,
 <<70, 79, 82, 49, 0, 0, 6, 28, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 150,
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:phrase, 0}}
iex(12)> Greeter.hello ["シューゴ", "レナ"]
"ようこそ, シューゴ, レナ"
```

- デフォルト引数は `argument \\ value` ノカタチで宣言するみたい
- ガードと組み合わせると少しめんどくさい

```elixir
iex(13)> defmodule Greeter do
...(13)>   def hello(names, country \\ "en")
...(13)>   def hello(names, country) when is_list(names) do
...(13)>     names
...(13)>     |> Enum.join(", ")
...(13)>     |> hello(country)
...(13)>   end
...(13)>   
...(13)>   def hello(name, country) when is_binary(name) do
...(13)>     phrase(country) <> name
...(13)>   end 
...(13)> 
...(13)>   defp phrase("en"), do: "Hello, "
...(13)>   defp phrase("es"), do: "Hola, "
...(13)> end
warning: redefining module Greeter (current version defined in memory)
  iex:13

{:module, Greeter,
 <<70, 79, 82, 49, 0, 0, 6, 248, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 190, 
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115, 
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:phrase, 1}}
iex(14)> Greeter.hello ["シューゴ", "レナ"]
"Hello, シューゴ, レナ"
iex(15)> Greeter.hello ["シューゴ", "レナ"], "es"
"Hola, シューゴ, レナ"
```

