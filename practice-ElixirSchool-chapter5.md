# 5.Control Structuresを読んで
- 制御構文には `if/unless`, `case`, `cond`, `with` がある
- `if` 文でfalse判定になるのは、nilである場合とboolean値がfalseである場合である。
- C言語等のように0がfalse判定されることはない

```elixir
iex(1)> if 1 do
...(1)>     IO.puts("1はtrue")
...(1)> end
1はtrue
:ok
iex(2)> if 0 do
...(2)>     IO.puts("0もtrue")
...(2)> end
0もtrue
:ok
```

- else文も書ける
```elixir
iex(3)> if is_integer("矢澤にこ") do
...(3)>    IO.puts("数字です")
...(3)> else
...(3)>    IO.puts("数字じゃないです")
...(3)> end
数字じゃないです
```

- unlessはif notみたいな感じ。

- case文は複数のマッチングに使える。他言語のswitch文みたいなもの。
- どの条件にも入らなかった場合は `_` を使って指定する
- もしどの条件にも当てはまらないものを処理していないと、`CaseClauseError`が発生する

```elixir
iex(4)> case {:ok, "Hello World", :key, "こんにちは"} do
...(4)>    {:ok, result} -> result
...(4)>    {:error} -> "Uh oh!"
...(4)> end
** (CaseClauseError) no case clause matching: {:ok, "Hello World", :key, "こんにちは"}
    
iex(4)> case {:ok, "Hello World", :key, "こんにちは"} do
...(4)>    {:error} -> "Uh oh!"                         
...(4)>    {:ok, result} -> result                      
...(4)>    _ -> "うーん"
...(4)> end
"うーん"
iex(5)> case {:ok, "Hello World", :key, "こんにちは"} do
...(5)>    {:ok, result} -> result                      
...(5)>    {:error} -> "Uh oh!"                         
...(5)>    {:ok, result, :key, value} -> result <> " " <> value
...(5)> end
"Hello World こんにちは"
```
- case 文読み終わったと思ったら、ピン演算子やリストと合わせる方法もあるそう（私は今のところ使い方が思いつかないが…）
- condは`else if`や`elsif`のように使える。
- 一番最初にマッチしたものが優先される
- `else`に当たる部分は `true ->` で書く

```elixir
iex(6)> cond do
...(6)>     2 + 2 == 5 ->
...(6)>         "多分違いますね"
...(6)>     2 * 2 == 4 ->
...(6)>         "アッてますね"
...(6)>     1 - 1 == 0 ->
...(6)>         "ココには来ないですね"
...(6)> end
```

- `with` は取り出しで使えるらしい。if-letっぽい…？
- ないものを指定するとerrorになる
- errorになった場合はelseで処理を記述可能

```elixir
iex(7)> love_live = %{yazawa: "にこ", tojo: "のぞみ"}
%{tojo: "のぞみ", yazawa: "にこ"}
iex(8)> with {:ok, first} <- Map.fetch(love_live, :yazawa),
...(8)>      {:ok, last} <- Map.fetch(love_live, :tojo),
...(8)>      do: last <> " & " <> first
iex(9)> with {:ok, first} <- Map.fetch(love_live, :yazawa),
...(9)>      {:ok, last} <- Map.fetch(love_live, :ayase),  
...(9)>      do: last <> " & " <> first                    
:error
```

厳格に型のチェックとかできそうな機構があって少し安心できるかも？
