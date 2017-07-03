# 12.Testingを読んで

ソフトウェア開発においてテストは重要。ElixirではExUnitというものが使える。

- ExUnitはテストフレームワークに必要なものをすべて備えている
- ExUnitを使うためには `.exs` の拡張子でプログラムを書く必要がある
- テストを行う前に ExUnit.start() を呼ぶ必要がある。普通、`test/example_test.exs` で行われる
- 以前のサンプルで作ったmixのプロジェクトで`test/example_test.exs`を見ると、簡単なテストが作成されている。

```elixir
defmodule ExampleTest do
  use ExUnit.Case
  doctest Example

  test "the truth" do
    assert 1 + 1 == 2
  end
end
```

- projectのルートフォルダで`mix test`と打ち込むと、テストが走る


- `assert` はshould, expectくらいの意味で使われる
- assertで評価される値はtrueが期待される
- もし結果が違う場合はfailする

```
[07/01 22:50:44] $ mix test                                      (git)-[master]


  1) test the truth (ExampleTest)
     test/example_test.exs:5
     Assertion with == failed
     code:  1 + 1 == 39
     left:  2
     right: 39
     stacktrace:
       test/example_test.exs:6: (test)

.

Finished in 0.08 seconds
2 tests, 1 failure

Randomized with seed 592997
```

```elixir
defmodule ExampleTest do
  use ExUnit.Case
  doctest Example

  test "the truth" do
    assert 1 + 1 == 39
  end
end
```

- `refute` はassertに似ているが、assertがtrueになることを期待しているのに対し、refuteはfalseになることを期待して書く
- エラーが起こりうるassertの場合は、`assert_raise`を使う。詳しくは次章
- 送信するメッセージのテストが必要な場合もある。その際は`assert_received`を使う（日本語版に記載なし）

- `capture_io` と `capture_log`
- ExUnit.CaptureIO を使うと、元の動作を変えずにログを取得できる
- `capture_io` はコンソールへの出力をテスト対象にする
- `capture_log` はLoggerでの出力をテスト対象にする

- Test Setup
- テストの前にインスタンスのsetupが必要な場合がある
- `setup_all`や`setup`でやりましょう
- `setup`は各テストの前に、`setup_all`は1度だけ呼ばれる

- Mocking -> 結論から言うと使わないでください
- ちゃんとした設計ならば、そこまで問題のあるコード構成にならないはず
- 必要ならbehaviousとコールバックをうまく使えば良い

## 英単語リスト
- obvious: 明らかに
- abuse: 乱用する、乱用、悪用、酷使
- moderation: 明らかに

