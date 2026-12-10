# TypeSpec のハイライトと記事の標準コマンドへの修正

確認日: 2026-10-12

## ハイライトは TypeSpec 本来の言語指定を使う

以前のローカルプレビューは Zenn CLI 0.1.153 の Prism を使っており、TypeSpec の文法に対応していなかった。
TypeScript、Java、GraphQL、C#、Protobuf、Rust の実際のトークン分類を比較した。
TypeScript は model/scalar や型参照を十分に認識せず、ほかの言語も TypeSpec の役割とは異なる分類が残った。
旧 CLI の中では Java が比較的近いが、TypeSpec 用の文法を使える構成を優先した。

[現在の Zenn](https://zenn.dev/zenn/articles/markdown-guide#コードブロック)と[公式 CLI 0.5.6 の renderer](https://github.com/zenn-dev/zenn-editor/blob/ea0cb04a46d3a777191a22b9ead82259a9206426/packages/zenn-markdown-html/src/utils/highlight.ts)は Shiki を使う。
Shiki の利用版には `typespec`（別名 `tsp`）の文法が含まれている。
[公式 TypeSpec の文法](https://github.com/microsoft/typespec/blob/typespec-stable%401.17.0/grammars/typespec.json)に沿って、宣言語・型・プロパティ・decorator・操作名を分けて扱える。

Zenn リポジトリの既存 CLI を `0.5.6` に更新し、package.json と lockfile で固定した。
配布元が公式 zenn-dev/zenn-editor であること、Node >=22.12.0 を要求し、使用中の Node 24.18.0 で動くことを確認した。
記事の2つのフェンスは `typespec` に戻し、コード内容は変更していない。
ブラウザでも `shiki github-dark` による7色のネイティブ表示を確認した。
モデルと HTTP 操作、同期確認のコマンドは表示幅と内容幅がともに702pxで、横スクロールなしで確認できた。
Mermaid の描画、補足の開閉、下書き表示が正常で、console の error と warn は0件だった。
表示画像は `tmp/zenn-preview/native-models.jpg`、`native-operation.jpg`、`native-sync.jpg`、`native-full.jpg` に保存した。

比較の記録とトークン解析は `tmp/zenn-typespec-highlighting.md`、`tmp/zenn-typespec-grammar-comparison.json` に保存している。

## 独自スクリプトの呼び出しを本文から撤去する

| 以前の説明 | 修正した説明 |
| --- | --- |
| `npm run openapi` | TypeSpec の公式 CLI を `npx --no-install tsp compile api/main.tsp --emit @typespec/openapi3` で直接実行 |
| `bin/check` による同期確認 | `tsp compile --output-dir` で一時出力し、`diff -u` で保存済みの YAML と比較してから RSpec を実行する手順を提示 |
| `bin/check` による演習の成功確認 | `bundle exec rspec` を直接実行し、RSpec の結果を提示 |
| 独自の `OpenAPI matches api/main.tsp.` 出力 | 削除。実際の RSpec の件数と結果を示す |
| 生成コマンドが Swagger UI の配置も行う | 生成と UI の YAML 配信・assets 配置を区別する |

本文の準備も `bundle install`、`npm ci`、`bundle exec rails db:prepare` で明示した。
依存と DB の準備は元リポジトリで済ませ、その後に依存だけを共有する演習用コピーを作る順にした。
本文・構成案の全体検索で、独自コマンドの呼び出しが残っていないことを確認した。
アプリの既存スクリプトと CI は変更していない。記事でその処理内容を標準コマンドとして説明する修正である。

根拠は[公式 CLI 資料](https://typespec.io/docs/handbook/cli/)、[公式設定資料](https://typespec.io/docs/handbook/configuration/configuration/)、利用版1.17.0の CLI help と実装で確認した。
`--emit` は設定の emitter と重複実行されず、`--output-dir` は既存の emitter 設定を保って出力先を上書きする。

## 実行と差分の検証

独立した checkout で記事の標準コマンドを実行した。

- 明示的な `--emit` の有無の両方で、保存済みの OpenAPI と同じ YAML を生成。
- 一時ディレクトリへの生成・比較・RSpec の組み合わせは36件成功。
- 比較対象に差を作ると `diff` は exit 1 になり、RSpec に進まない。
- `completed` を必須追加して再生成すると36件中12件が欠落の契約違反で失敗。
- serializer を修正すると、テストを変えずに36件成功。
- `public/openapi.yaml` と Swagger UI assets は TypeSpec CLI の直接実行では配置されないことも確認。

検証ログは `/private/tmp/tasks-direct-cli-verify.8WQ7hJ/logs-explicit-emitter/` と、そのコピー `tmp/zenn-preview/direct-cli-logs/` に保存した。
元のアプリ、TypeSpec、OpenAPI、RSpec は不変で、既存の未コミット変更も保持した。
Zenn の既存 Jest 記事は SHA-256 が不変だった。
記事のコード・CLI・前提について、公式資料担当による交差レビューも完了した。

更新した Zenn CLI のインストール時には、npm audit が sprintf-js の DoS advisory に由来する依存関係の中程度5件を報告した（高・重大は0件）。
結果は `tmp/zenn-preview/zenn-056-audit.json` に保存した。
監査が提案する強制的な版変更は行っていない。
プレビューは引き続き 127.0.0.1 だけで起動し、`published: false` を保持している。
公開・commit・push は行っていない。
