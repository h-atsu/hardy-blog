# hardy-blog

Hugo と [Stack](https://github.com/CaiJimmy/hugo-theme-stack) テーマで構築したブログです。
Hugo Extended のバージョン管理には [mise](https://mise.jdx.dev/) を使用しています。

## 必要なもの

- Git
- mise

mise をまだインストールしていない場合は、[mise の公式ドキュメント](https://mise.jdx.dev/getting-started.html)を参照してください。

## 初回セットアップ

リポジトリをサブモジュール込みでクローンし、Hugo Extended をインストールします。

```sh
git clone --recurse-submodules <repository-url>
cd hardy-blog
mise install
```

すでに通常の `git clone` を済ませている場合は、テーマを次のコマンドで取得できます。

```sh
git submodule update --init --recursive
mise install
```

インストールを確認するには、次を実行します。

```sh
mise exec -- hugo version
```

出力に `extended` が含まれていれば準備完了です。

## ローカル開発サーバー

下書きを含めてサイトを起動します。

```sh
mise exec -- hugo server --buildDrafts
```

ブラウザで <http://localhost:1313/> を開いてください。ファイルを変更すると、自動的に再ビルドされてブラウザへ反映されます。終了するときはターミナルで `Ctrl+C` を押します。

mise をシェルに有効化済みの場合は、短く次のようにも実行できます。

```sh
hugo server -D
```

同じネットワーク上の別端末から確認するときは、明示的にバインドします。

```sh
mise exec -- hugo server -D --bind 0.0.0.0
```

## 記事の作成

このリポジトリでは、記事本文と画像を一緒に管理しやすい「ページバンドル」形式を使用します。

```sh
mise run new-post my-first-post
```

引数には、英小文字・数字・ハイフンで構成した記事の slug を指定します。

作成されるファイルの例です。

```toml
+++
date = '2026-07-11T12:00:00+09:00'
draft = true
title = 'My First Post'
+++

ここに Markdown で本文を書きます。
```

記事と同じディレクトリに画像を置き、本文から相対パスで参照できます。

```text
content/post/my-first-post/
├── index.md
└── cover.jpg
```

```md
![画像の説明](cover.jpg)
```

執筆中は `draft = true` のまま `hugo server -D` で確認します。公開するときは Front Matter の `draft` を `false` に変更してください。

## 本番用ビルド

```sh
mise exec -- hugo --minify
```

生成結果は `public/` に出力されます。`public/` は生成物のため Git の管理対象外です。ビルド前に `config/_default/hugo.toml` の `baseURL`、サイト名、言語などがデプロイ先に合っていることを確認してください。

下書きは通常の本番ビルドには含まれません。生成物を消してから再ビルドしたい場合は、次のように Hugo 自身のクリーンアップ機能を利用できます。

```sh
mise exec -- hugo --cleanDestinationDir --minify
```

## ディレクトリとファイルの役割

| パス | 役割 |
| --- | --- |
| `archetypes/` | `hugo new content` で使われる新規コンテンツのひな形 |
| `assets/` | Hugo Pipes で処理する SCSS、JavaScript、画像などの素材 |
| `config/_default/` | サイト全体、言語、メニュー、テーマなどの設定ファイル |
| `content/` | 記事や固定ページなど、サイトの本文 |
| `content/post/` | ブログ記事。原則として記事ごとのディレクトリに `index.md` と画像を配置 |
| `data/` | テンプレートから参照する JSON、YAML、TOML などの構造化データ |
| `i18n/` | 多言語対応で使用する翻訳文字列 |
| `layouts/` | HTML テンプレート。ここに置いたファイルはテーマ側の同名テンプレートを上書き |
| `static/` | 加工せずサイト直下へコピーするファイル。例: `static/favicon.ico` |
| `themes/hugo-theme-stack/` | Stack テーマ本体。Git サブモジュールとして管理 |
| `public/` | Hugo のビルド出力。自動生成され、Git 管理対象外 |
| `resources/_gen/` | Hugo が生成した処理済みアセットのキャッシュ。Git 管理対象外 |
| `config/_default/hugo.toml` | サイト全体の基本設定（URL、タイトル、テーマ、言語など） |
| `config/_default/params.toml` | Stack テーマ固有の設定（サイドバー、記事表示、ウィジェットなど） |
| `mise.toml` | 開発に使用する Hugo Extended のツール定義 |
| `.gitmodules` | テーマの Git サブモジュール設定 |

テーマをカスタマイズするときは、可能な限り `themes/hugo-theme-stack/` を直接編集せず、ルートの `layouts/` や `assets/` に同じ相対パスのファイルを置いて上書きします。これにより、テーマ更新時の競合を減らせます。

## よく使うコマンド

| 目的 | コマンド |
| --- | --- |
| Hugo をインストール | `mise install` |
| 下書き込みでローカル起動 | `mise exec -- hugo server -D` |
| 新しい記事を作成 | `mise run new-post <slug>` |
| 本番用にビルド | `mise exec -- hugo --minify` |
| 設定を一覧表示 | `mise exec -- hugo config` |
| テーマを取得・復元 | `git submodule update --init --recursive` |
| テーマをリモートの最新版へ更新 | `git submodule update --remote themes/hugo-theme-stack` |

テーマ更新後はローカル表示と本番ビルドを確認し、サブモジュールの変更を通常の Git 変更と同様にコミットしてください。

## 設定を変更する場所

サイトの基本設定は [`config/_default/hugo.toml`](config/_default/hugo.toml) にあります。URL、タイトル、言語、タイムゾーン、パーマリンクなどを変更できます。

テーマ固有の設定はプロジェクト側の [`config/_default/params.toml`](config/_default/params.toml) にあります。利用できる設定項目は、テーマ内の [`config/_default/params.toml`](themes/hugo-theme-stack/config/_default/params.toml) も参考にしてください。

読了時間はサイト全体では非表示にし、`content/post/_index.md` の cascade 設定によってブログ記事だけ表示しています。表示範囲を変える場合は、プロジェクト側の `params.toml` にある `article.readingTime` と、[`content/post/_index.md`](content/post/_index.md) の `cascade.readingTime` を調整してください。

## トラブルシューティング

### テーマが見つからない

`themes/hugo-theme-stack/` が空、またはテーマ関連のエラーが出る場合は、サブモジュールを初期化します。

```sh
git submodule update --init --recursive
```

### `hugo: command not found` と表示される

mise 経由で Hugo をインストールし、`mise exec --` を付けて実行します。

```sh
mise install
mise exec -- hugo version
```

### 下書きの記事が表示されない

`draft = true` の記事は通常のサーバーや本番ビルドから除外されます。開発時は `-D` または `--buildDrafts` を付けて起動してください。
