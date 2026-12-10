# TypeSpec × openapi_first 記事・サンプルのレビュー結果

確認日: 2026-10-12

記事の構成案、既存原稿、参考文献、サンプルの実装と演習を、読みやすさ・技術的正確さ・実行再現性の3視点でレビューした。
各視点の指摘を反映して再レビューし、文章の流れはさらに最終確認した。
重要な不一致は解消した。全文の再生成はまだ行っていない。

## 記事の主張と読者が確認できること

伝える中心は、TypeSpec を正本として生成した OpenAPI から検証条件を読み込めば、契約の条件をテストへ個別に写す作業が減る、という開発体験である。
仕様変更後も同じ request spec で実装への適合を確認できるため、AI エージェントへの委任にも使える。
その効果は `completed` を追加する演習で実測した。

構成案は、結論とサンプルの紹介から始め、TypeSpec の記述、OpenAPI の生成、openapi_first の検証、仕様変更の演習、AI への委任、おわりにの順にする。
各節は最大3つの箇条書きに保ち、本文生成時の説明内容を整理した。
参考文献はおわりにの後へ置く。

## 指摘と修正の対応

| 分類 | 問題・判断事項 | 根拠 | 対応と確認 |
| --- | --- | --- | --- |
| 必須修正 | 演習で仕様の変更が先に現れ、準備を飛ばせる | README の起動・作業コピー手順と実行検証 | 変更前にセットアップ、作業コピー、`bin/check` 成功を確認する案内を追加。既存原稿にも変更前の位置へ反映 |
| 必須修正 | 観測だけを紹介すると、不適合を失敗にする設定が伝わらない | v4.2.0 の Test.setup/install と Callable | 読み込み、`Test.setup`、`Test.observe` の両方を構成案に明記。設定全体は実際の support ファイルへ案内 |
| 必須修正 | 契約への適合と業務上の正しさを混同しやすい | 生成された `completed` の required/boolean と演習 | 常に `false` でも型の条件を満たすと説明。`done` との関係を保証するには、別途業務テストを追加すると明記 |
| 必須修正 | 「仕様変更なら必ず失敗」「AI の品質をすべて保証」と読める余地 | 契約検証の対象と現行 spec | 変更後の契約に違反した場合に失敗すると限定。対象はテストで実行した HTTP の、OpenAPI に記述した制約。仕様の妥当性・認証認可・業務動作は別途確認 |
| 用途に応じた改善 | バージョン表が主題より広い | ユーザーの編集方針と実際の依存 | 記事の表は TypeSpec 1.17.0 と openapi_first 4.2.0 の2つに限定。OpenAPI の生成版を含む動作環境は README と lockfile へ案内 |
| 用途に応じた改善 | 「同じテスト」の仕組みが見えにくい | 現行 request spec と契約テスト設定 | 短い request spec と設定の入口を第3節で示す方針に変更。HTTP を実行するテストへ仕様からの照合が加わることを説明 |
| 用途に応じた改善 | 生成物の同期確認が新しい構成から落ちていた | `bin/check-openapi`、`bin/check`、CI | 再生成忘れと生成物だけの編集を同期チェックで検出する説明を第2節へ復帰 |
| 用途に応じた改善 | 可変の README だけでは検証時点が分からない | ローカル HEAD と演習開始時点 | 検証済みコード `7e536a1` の固定リンクを1つ残した。アプリコードは今回変更していない |
| 用途に応じた改善 | 検証済みの値と Rails params の関係が構成案から落ちていた | v4.2.0 ValidatedRequest と現行 controller | `env[OpenapiFirst::REQUEST]` の `parsed_*` を使い、Rails params は自動置換されないと補足。既存原稿の未知 query の説明もサンプルの設定に限定 |
| 用途に応じた改善 | 依存の版が README で一部省略されていた | lockfile と Ruby での実ロード | sqlite3 2.9.6、Puma 7.2.1、Rack 3.2.7、json_schemer 2.5.0 を README へ補足 |

本文では、演習の成功結果を先に見せ、検証範囲の説明を別の段落へ分ける。
設定の全コードや未使用機能の解説を本文に詰め込まず、必要な条件と実ファイルへの参照を残す。

## 公式推奨・選択肢・サンプルの判断

公式 README は定義の登録による共有を案内し、レスポンス検証ミドルウェアより Contract Testing を推奨している。
現行アプリは Rails 初期化時に契約を登録し、実行時は `/api` 以下を RequestValidation で検証する。
レスポンスは RSpec の request spec を Test.observe で観測する構成を維持した。
観測方式は公式に複数あり、observe 自体が唯一の推奨方式であるとは説明しない。

v4.2.0 の `ignored_unknown_status` の既定値は `[401, 404, 500]` で、名前から想像する「未知ステータス」だけでなく、そのステータスのレスポンス不適合でも例外を抑制する。
このサンプルは契約に含めたエラー応答も確認するため `[]` にしている。
415 は媒体型の照合により通常の観測でレスポンス検証が省かれるため、現行の専用補足検証を維持した。
これらはサンプル固有の条件として README へ案内し、gem の既定動作とは区別する。

正常系の期待ステータス・保存・絞り込み・部分更新、異常系の 4xx・エラー本文・副作用の確認は、通常の RSpec expectation も使う。
入力拒否の確認では実際の RequestValidation を通す。
契約のカバレッジは、入力値や業務分岐の網羅率ではない。
レスポンス検証はアプリ処理後であり、契約違反が DB 更新を自動的に取り消すわけではない。

TypeSpec 1.17.0 の emitter の OpenAPI 出力版の既定値は 3.0.0 で、サンプルは `tspconfig.yaml` で 3.1.0 を明示する。
記事の導入に生成版の表記は不要だが、「TypeSpec は常に OpenAPI 3.1 を生成する」と一般化しない。
現行の閉じたオブジェクト、必須項目、文字数、enum、4つの操作は利用版の gem で検証できている。
Sentry、認証基盤、別の契約テスト gem などは追加していない。

## 技術的な主張と一次資料

参考文献に掲載する9つの公式リンクは、HTTP 200 を確認した。
更新される TypeSpec のドキュメントは、必要な主張を 1.17.0 の公式ソースとも照合した。

| 主張・確認箇所 | 一次資料 |
| --- | --- |
| 型と操作を記述する言語、利用版の実装 | [TypeSpec の言語概要](https://typespec.io/docs/language-basics/overview/)、[TypeSpec 1.17.0](https://github.com/microsoft/typespec/tree/typespec-stable%401.17.0) |
| OpenAPI の生成、出力版の設定と既定値 | [OpenAPI emitter](https://typespec.io/docs/emitters/openapi3/reference/emitter/)、[1.17.0 の emitter 設定実装](https://github.com/microsoft/typespec/blob/typespec-stable%401.17.0/packages/openapi3/src/lib.ts#L201-L213) |
| 生成する HTTP API の記述形式 | [OpenAPI Specification 3.1.0](https://spec.openapis.org/oas/v3.1.0.html) |
| 定義の登録、入力検証、レスポンスには契約テストを推奨 | [openapi_first v4.2.0 README](https://github.com/ahx/openapi_first/blob/v4.2.0/README.md) |
| Rails への組み込み例と middleware | [v4.2.0 の Rails サンプル](https://github.com/ahx/openapi_first/tree/v4.2.0/examples/rails_app)、[Rails on Rack](https://guides.rubyonrails.org/v8.1/rails_on_rack.html) |
| setup と観測、検証エラーの扱い | [Test 実装](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/test.rb)、[Callable](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/test/callable.rb#L12-L19) |
| 契約テストの既定値と例外抑制 | [Test の設定](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/test/configuration.rb#L9-L21) |
| 415 の通常の応答検証が省略される条件 | [Definition](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/definition.rb#L126-L138) |
| parsed_* と検証済みの値 | [ValidatedRequest](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/validated_request.rb#L35-L62) |

AI エージェントに任せやすいという結論は、この共通の検証条件を使えることに基づく記事の評価である。
公式資料が AI 開発の品質を保証している、または AI の誤りをすべて検出できるとは説明しない。

## 実行検証

| 検証 | 結果 |
| --- | --- |
| 主リポジトリの `bin/check` | OpenAPI 同期確認・Swagger UI assets の配置・DB 準備・RSpec が成功。36 examples, 0 failures、exit 0。担当による確認後、root でも最終実行 |
| 独立した作業コピーの変更前 `bin/check` | 36 examples, 0 failures、exit 0 |
| 作業コピーで TypeSpec の Task に `completed: boolean` を追加し、`npm run openapi` | required と boolean が生成物へ反映され、生成成功 |
| そのまま `bundle exec rspec` | 36 examples, 12 failures、exit 2。12件すべて `ResponseInvalidError` で completed の欠落を検出 |
| JSON の生成に `completed` を追加し、`bin/check` | 36 examples, 0 failures、exit 0。request spec と契約テスト設定は変更せず成功 |
| 元の API・controller・OpenAPI・spec の保持 | 作業コピー内で演習したため、主リポジトリの該当ファイルは不変 |
| 最終差分と構成案の点検 | `git diff --check` 成功。未追跡の構成案・レビュー記録にも末尾空白なし。6節各最大3箇条書き、バージョン表2項目を確認 |

今回の演習では completed と status の業務上の関係を検証する expectation を追加していない。
「同じテストで成功」は、追加した必須項目と型の条件への適合を示す。

独立した検証用 checkout とログは `/private/tmp/tasks-article-verify.OdIh04/` に保持した。
ログのコピーは主リポジトリの `tmp/article-review-start/demo-logs/` にも保存している。
tmp のファイルは Git 管理対象ではない。
ライブラリ自体の網羅テストや、変更のない振る舞いを重ねて確認する新規テストは追加していない。

## 変更したファイルと残した判断

- `docs/article-outline.md`: 合意したタイトルと6節の構成を保ち、主張・説明順・実演の前提・参考文献を修正。
- `docs/article.md`: 既存原稿の演習準備、版の紹介、未知 query の説明範囲を必要最小限で修正。既存の未コミットの監査修正を保持。
- `README.md`: 主題外の依存バージョンをリポジトリ側に補足。
- `docs/article-review.md`: 今回の判断と根拠、実測結果を記録。

現行のアプリコード、TypeSpec、生成済み OpenAPI、RSpec、CI に新たな不具合は見つからず、変更しなかった。
公式に沿って動く既存の方式を維持し、レビューを理由に別の検証基盤を追加しない判断とした。

サンプルの GitHub リポジトリは PRIVATE であり、匿名の読者は現在アクセスできない。
記事を将来公開する前には、読者がアクセスできるサンプルの提供方法を決める必要がある。
公開範囲は変更していない。

今回はローカルのレビューと修正までで、commit・push・Zenn への公開はしていない。
Zenn リポジトリの既存プレビュー原稿も変更していない。
新構成の全文を生成した時点で、本文のコード例・実測値・Zenn 表示を改めて照合する。
