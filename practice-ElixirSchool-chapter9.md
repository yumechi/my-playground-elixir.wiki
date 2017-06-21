# 9.Mixを読んで 

- ファイル、モジュール、ライブラリの管理システムである。
- コンパイルの指定とかもココで行う。詳しくは `mix help`
- 新しいプロジェクト名を作るときは `mix new [project_name]` コマンドを打ち込む
- するとテンプレートなどが勝手にできる
- 一部フォルダ構造を除くけれども、このフォルダ配下のようになる
- https://github.com/yumechi/elixir_practice/tree/master/elixir_school/example
- 設定ファイルは `mix.exs`、各パラメータは下記のような形

```elixir
  def project do
    [app: :example,     # アプリケーション名
     version: "0.1.0",  # アプリケーションバージョン
     elixir: "~> 1.4",  # elixirバージョン
     build_embedded: Mix.env == :prod,
     start_permanent: Mix.env == :prod,
     deps: deps()] # バージョン依存情報
  end
```

- 今までと同じようにインタラクティブ実行も可能 `iex -S mix` を使う
- `mix compile` をルートフォルダ（mix.exs があるフォルダ）で実行するとコンパイルされる
- `./_build/test/lib/example/ebin/example.app` とか `_build/dev/lib/example/ebin/example.app` にできる
- このappファイル実行しようとしてもできなかった… どういう仕様なんだろう…（説明は特になかった）
- コンパイルに成功した場合は下記のログが出力される

```sh
Compiled lib/example.ex
Generated example app
```

- 依存性の管理は `deps()` メソッドの中に書く
- 例では `phoenix` というslimのテンプレートを作成するライブラリを入れているみたい
- その後、 `mix deps.get` でライブラリがインストールされる
- この時、インストールするかどうかの質問されたかも（y/nとかそんな感じ）
    - バージョンの問題？
    - インストールできたけど、結構警告出ているような感じだった
- `mix` は3つの環境で動作。特定の環境でライブラリが動作するようにも設定できる（例えば、開発時とテスト時のみ使うライブラリを指定するなど）
- `:dev` 初期状態
- `:test` これは`mix test`実行時に使われる
- `:prod` 製品版リリース
- 環境は Mix.env で取得可能。`MIX_ENV`を書き換えることでビルド環境を変更可能。

