# 【スキーマ駆動】TypeSpec × OpenAPI First の開発体験がとても良い

TypeSpec と openapi_first を組み合わせると、テストで実行した Rails の API が仕様に適合しているかを機械的に検証できます。
仕様変更後も同じテストで API 契約への適合を確認できるので、AI エージェントにも実装を任せやすくなります。
このスキーマ駆動の開発体験がとても良かったので紹介します。

API 契約との照合をテストに任せられる分、レビューでは仕様の妥当性や業務の振る舞いに集中しやすくなります。
ここでいう API 契約は、リクエストとレスポンスの型や必須項目、HTTP ステータスなど、仕様に記述した条件です。
その仕様を先に決め、ドキュメントと実装の検証に使う進め方を、この記事ではスキーマ駆動開発と呼びます。

この記事に合わせて、実際の動作確認とデモを体験できる[サンプルアプリ](https://github.com/AudioStakes/rails-typespec-openapi-first-sample)を作りました。
タスクの一覧取得、作成、取得、更新を Swagger UI から試し、仕様変更によるテストの失敗と実装修正による成功を確認できます。
セットアップと演習の手順はリポジトリの README にまとめています。
以降は、このサンプルの仕様と実装を使って説明します。

**動作確認に使用したバージョン**

| 技術 | バージョン |
| --- | --- |
| TypeSpec（`@typespec/compiler`） | 1.17.0 |
| openapi_first | 4.2.0 |

Rails や RSpec などの動作環境、生成する OpenAPI の版、依存関係の詳細は、[リポジトリの README](https://github.com/AudioStakes/rails-typespec-openapi-first-sample#readme)と lockfile にまとめています。
検証時点のコードはコミット [`7e536a1`](https://github.com/AudioStakes/rails-typespec-openapi-first-sample/tree/7e536a1990c132a0e5b200ffaf793ea296643867)です。

## TypeSpec なら、TypeScript に似た構文で API の型と操作を記述できる

- TypeSpec は API 仕様を記述する言語で、型や必須項目、enum、HTTP の操作を TypeScript に似た構文で表現できる。
- サンプルの `api/main.tsp` からタスクの型と HTTP 操作を一つ抜粋し、仕様を読み書きする感覚を伝える。タスクを作成・取得・更新する API が説明の題材になる。

## TypeSpec を正本にして、OpenAPI を自動生成できる

- サンプルの `api/main.tsp` を正本とし、OpenAPI emitter で `openapi/openapi.yaml` を生成する。TypeSpec の標準 CLI を `npx --no-install tsp compile api/main.tsp --emit @typespec/openapi3` で直接実行する。生成先などは `tspconfig.yaml` で設定する。
- 仕様の変更は TypeSpec に反映し、生成済みの OpenAPI を直接修正せずに管理する。標準 CLI の一時ディレクトリへの再出力と `diff`、RSpec の組み合わせを示し、再生成忘れや生成物だけの変更を検出する。CI も生成物比較と契約テストを行う。
- 同じ OpenAPI を Swagger UI での仕様表示と API 実行、Rails の入力検証、RSpec の契約テストに使い、仕様と検証条件の共通基準にする。

## openapi_first は OpenAPI に基づいて、実際のリクエストとレスポンスを検証できる

- サンプルの `config/initializers/openapi_first.rb` で OpenAPI を登録して共有し、RequestValidation で型や必須項目、enum などの制約に合わない入力を業務処理の前に拒否する。検証済みの値は `env[OpenapiFirst::REQUEST]` の `parsed_*` から読み、Rails の `params` は自動で置き換わらないことを短く補足する。
- レスポンスの検証には、[公式が推奨する契約テスト](https://github.com/ahx/openapi_first/blob/v4.2.0/README.md#response-validation)を使う。Rails 環境の読み込み後に行う `OpenapiFirst::Test.setup` と `OpenapiFirst::Test.observe(Rails.application)`、既存の request spec を示し、設定と観測の両方が必要なことを説明する。利用版では Test は gem の autoload で読み込まれる。設定全体は `spec/support/openapi_contract.rb` を参照する。
- 型や必須項目の照合を契約テストに任せつつ、期待するステータスや保存結果は通常の RSpec expectation でも確認する。エラー応答を見逃さないためのこのサンプルの設定と、415 応答の補足検証は README を参照する。テストで実行していない経路や条件の応答まで保証する仕組みではない。

## 仕様に変更を加えたあとも、同じテストで API 契約への適合を確認できる

- 元のリポジトリで `bundle install`、`npm ci`、`bundle exec rails db:prepare` により準備し、演習用の作業コピーを作る。まず TypeSpec の標準 CLI と `bundle exec rspec` が成功することを確認し、仕様変更後も同じ CLI と RSpec を実行する。変更するファイルと標準コマンドを示す。
- サンプルではレスポンスに `completed` を必須項目として追加し、その項目を返さない実装が契約違反で失敗する様子と、不足項目を示すエラーを見せる。
- コントローラーを修正して `completed` を返すと、テストファイルを変えずに同じ `bundle exec rspec` が成功する。その結果を示してから、検証範囲を別の段落で説明する。検証できたのは項目の存在と boolean 型であり、常に `false` を返してもその条件は満たす。`status` が `done` のときだけ `true` になることを保証するには、別途業務テストを追加する。また、既存の応答が変更後の契約にも適合する場合、仕様変更による失敗は起きない。

## API 仕様への適合を機械的に検証できるので、AI エージェントに実装を任せやすくなる

- AI エージェントが実装とテストの期待値を同じ誤解から作っても、合意した仕様から検証条件を読み込むことで、テストで実行した API が OpenAPI に記述した制約に違反していれば検出できる。
- 生成物の同期確認と契約テストを CI でも共有できること、TypeSpec の差分と仕様の妥当性をレビューすることを短い箇条書きで示す。認証認可や業務上の正しさ、入力値や分岐の網羅は別途テストで確認する。

## おわりに

- TypeSpec を正本にして OpenAPI を生成し、openapi_first で実際の入出力を照合することで、仕様変更後も同じテストで API 契約への適合を確認できる。
- 契約との照合を機械に任せられる開発体験が良く、AI エージェントにも実装を任せやすくなる。仕様の妥当性と業務の振る舞いは、引き続きレビューと業務テストで確認する。

## 参考文献

- [TypeSpec 公式ドキュメント：言語の概要](https://typespec.io/docs/language-basics/overview/)：型と操作の記述方法。
- [TypeSpec 1.17.0 の公式リポジトリ](https://github.com/microsoft/typespec/tree/typespec-stable%401.17.0)：利用版の言語と関連ライブラリの実装。
- [TypeSpec 公式ドキュメント：OpenAPI emitter](https://typespec.io/docs/emitters/openapi3/reference/emitter/)：OpenAPI の生成と emitter の設定。
- [OpenAPI Specification 3.1.0](https://spec.openapis.org/oas/v3.1.0.html)：サンプルが生成する OpenAPI の仕様。
- [openapi_first v4.2.0 README](https://github.com/ahx/openapi_first/blob/v4.2.0/README.md)：定義の登録、入力検証、契約テストの推奨。
- [openapi_first v4.2.0 の公式 Rails サンプル](https://github.com/ahx/openapi_first/tree/v4.2.0/examples/rails_app)：Rails への組み込み方。
- [openapi_first v4.2.0 の契約テストの実装](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/test.rb)と[設定および既定値](https://github.com/ahx/openapi_first/blob/v4.2.0/lib/openapi_first/test/configuration.rb)：観測と検証の動作。
- [Rails Guides 8.1：Rails on Rack](https://guides.rubyonrails.org/v8.1/rails_on_rack.html)：利用版に対応する Rails の middleware の仕組み。
