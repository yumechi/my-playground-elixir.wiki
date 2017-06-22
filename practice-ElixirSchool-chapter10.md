# 10.sigil（シギル）を読んで 

- 文字列のための特殊な記法
- 小文字ならばエスケープや埋め込みを含むものを、大文字ならば含まないものを作る
    - `~c` 文字のリストを作る
    - `~r` 正規表現を作る
    - `~s` 文字列を作る
    - `~w` 単語のリスト（文字列のリスト？）を作る
    - `~N` NaiveDateTime構造体を作る（**日本語版elixirschoolには書いてない）
- 区切り文字には `<>` `{}` `[]` `()` `||` `//` `""` `''` が使える

```elixir
iex(1)> ~c|3 + 4 = #{3 + 4}|
'3 + 4 = 7'
iex(2)> ~C"3 + 4 = #{3 + 4}"
'3 + 4 = \#{3 + 4}'
iex(3)> ~s{3 + 4 = #{3 + 4}}
"3 + 4 = 7"
iex(4)> ~S{3 + 4 = #{3 + 4}}
** (SyntaxError) iex:4: unexpected token: }
    
iex(4)> ~S(3 + 4 = #{3 + 4})
"3 + 4 = \#{3 + 4}"
iex(5)> ~w[3 + 4 = #{3 + 4}]
["3", "+", "4", "=", "7"]
iex(6)> ~W<3 + 4 = #{3 + 4}>
["3", "+", "4", "=", "\#{3", "+", "4}"]
iex(7)> ~W'I am a home. In Japanese, "私はホメです"'
["I", "am", "a", "home.", "In", "Japanese,", "\"私はホメです\""]
```

- iex(4)の動作ちょっと怪しくない…？
- 正規表現はperlの正規表現オプション（PCRE, Perl Compatible Regular Expressions）を使える

```elixir
iex(8)> re = ~r/yumechi/i
~r/yumechi/i
iex(9)> "I am yumechi" =~ re
true
iex(10)> "Yumechi presents Kanolove" =~ re
true
iex(11)> "Y san mata sabotteru" =~ re     
false
iex(12)> "Watashi no yume chikyuujin" =~ re
false
iex(13)> "OishiiYumechikara" =~ re         
true
```

- 正規表現で便利な関数としては `Regex.split/2` がある
- すごい雑な例

```elixir
iex(16)> pattern = ~r/\d{3,4}/                
~r/\d{3,4}/
iex(17)> Regex.split(pattern, "123-4567a89")  
["", "-", "a89"]
iex(18)> Regex.split(pattern, "123-45b67a89")
["", "-45b67a89"]
iex(19)> Regex.split(pattern, "123-45b67aa89")
["", "-45b67aa89"]
iex(20)> Regex.split(pattern, "123-45b67a589")
["", "-45b67a", ""]
```

- `~s` と `~w` は省略
- NaiveDateTimeはタイムゾーン抜きのDateTimeを作るのに役立つようだ
```elixir
iex(21)> NaiveDateTime.from_iso8601("2015-01-23 23:50:07")  
{:ok, ~N[2015-01-23 23:50:07]}
iex(22)> NaiveDateTime.from_iso8601("2015-01-23 23:50:07") == {:ok, ~N[2015-01-23 23:50:07]}
true
```

- sigilを作ることもできる

```elixir
iex(8)> defmodule MySigils do
...(8)> def sigil_m(string, []), do: String.to_integer(string) * -1
...(8)> end
{:module, MySigils,
 <<70, 79, 82, 49, 0, 0, 5, 84, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 172,
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115,
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:sigil_m, 2}}
iex(9)> import Mysigils
** (CompileError) iex:9: module Mysigils is not loaded and could not be found
    
iex(9)> import MySigils
MySigils
iex(10)> ~m"113"
-113
iex(11)> ~m"-51" 
51
```


