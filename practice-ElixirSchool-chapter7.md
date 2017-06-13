# 7.Pipe Operator を読んで

`|>`について学ぶ。次のメソッドの第一引数として渡すことができる。

```elixir
foo(bar(baz(new_function(other_function()))))
```

これを

```elixir
other_function() |> new_function() |> baz() |> bar() |> foo()
```

こう書けるということ。

ただし、くれぐれも処理順には注意。

```elixir
iex(1)> "hosizora rin" |> String.split
["hosizora", "rin"]
iex(2)> "hosizora rin" |> String.split |> String.upcase
** (FunctionClauseError) no function clause matching in String.Casing.upcase/2
    (elixir) unicode/unicode.ex:411: String.Casing.upcase(["hosizora", "rin"], "")
iex(2)> "hosizora rin" |> String.upcase |> String.split
["HOSIZORA", "RIN"]
```

引数が2つ以上のメソッドにも使えるけど、その際はカッコをちゃんと付けるべき。

```elixir
iex(5)> "shibuya rin" |> String.ends_with? "rin" 
warning: parentheses are required when piping into a function call. For example:

    foo 1 |> bar 2 |> baz 3

is ambiguous and should be written as

    foo(1) |> bar(2) |> baz(3)

Ambiguous pipe found at:
  iex:5

true
iex(6)> "shibuya rin" |> String.ends_with?("rin") 
true
```


結論：いつ使えばいいの？

メソッドのネストが深くなってしまう場合に一番有効。他のプログラマーがカッコの対応を見間違える可能性を下げることができる。


