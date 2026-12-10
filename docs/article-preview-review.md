# 記事本文の作成と Zenn ローカル表示の確認

確認日: 2026-10-12

`docs/article-outline.md` に沿って `docs/article.md` を全文生成し、文章・技術・表示の3視点で指摘と修正を反復した。
文章と技術の第2巡では、重要な未解決事項はなかった。
ローカル表示用の原稿は `/Users/satoudaisuke/src/github.com/AudioStakes/zenn-content/articles/typespec-openapi-first-rails.md` に反映した。

プレビュー: [http://127.0.0.1:8010/articles/typespec-openapi-first-rails](http://127.0.0.1:8010/articles/typespec-openapi-first-rails)

## レビューで修正した点

| 観点 | 指摘 | 修正 |
| --- | --- | --- |
| 説明の流れ | 観測設定と既存 request spec の間で、例外設定の詳説に逸れていた | 主要な設定から request spec へ続けて説明。既定値と415応答の補足を、その説明後の折りたたみに移動 |
| 読者の負担 | AI 節で、未紹介のカバレッジ指標が突然登場した | 指標の話を外し、検証対象は実行した経路と条件で、入力・業務・権限の網羅はテストで設計すると説明 |
| 実行タイミング | Rails 初期化時に OpenAPI を生成するようにも読めた | 「生成済みの OpenAPI を Rails の初期化時に登録する」と明記 |
| 検証済みの値 | env に入る対象が曖昧だった | 検証結果のオブジェクトを env から取得し、parsed_* を使うと明記 |
| 既定値の範囲 | 応答不適合の例外抑制が gem 全体の挙動に読める余地があった | 「利用版の契約テストでは」と範囲を明記 |
| 実ファイルへの忠実さ | 前段の構成案に、不要な require の追加があった | v4.2.0 の Test の autoload と実際の Rails 読み込みを確認。本文は実ファイルの setup と observe を抜粋し、Rails 環境を読む前提を説明。構成案も修正 |
| Zenn の描画 | 正本を示す強調記法の `**` が露出した | 強調記法を外して、実際の描画で露出が消えたことを確認 |

## 技術と再現性の確認

- TypeSpec のモデルと操作、request spec、serializer の変更前の行が、実ファイルの抜粋と一致することを確認。
- 同じテストの成功・失敗・成功は、前回レビューの独立した作業コピーで実測した36件成功→12件失敗→36件成功を使用。今回の記事では app・仕様・テストを変更していない。
- 主リポジトリで `bin/check` を再実行し、OpenAPI 同期、Swagger UI の配置、DB 準備、36 examples, 0 failures、exit 0 を確認。
- 設定だけでは観測が始まらないこと、登録による共有、公式の Contract Testing 推奨、`ignored_unknown_status` の既定値、415 の補足、業務意味には別のテストが必要という説明を、利用版の公式ソースに照合。
- 参考文献の公式9リンクは HTTP 200。更新される TypeSpec docs は 1.17.0 の公式ソースとも照合。
- Zenn の折りたたみ記法は[公式の Markdown ガイド](https://zenn.dev/zenn/articles/markdown-guide)と実際の開閉で確認。

技術的な根拠の詳しい一覧は `docs/article-review.md` にある。
本文のバージョン紹介は TypeSpec と openapi_first の2つに限定した。

## 表示の確認

Zenn CLI 0.1.153 のローカルプレビューを Chrome で確認した。
タイトル、導入、バージョン表、7つの H2、14個のコードブロックと1個の Mermaid、参考文献が描画された。
Mermaid は図として表示され、折りたたみは初期状態で閉じ、開閉できる。
desktop では記事全体の横はみ出しがなく、長いコードとログは各ブロック内で横スクロールする。
console の error と warn は0件だった。

最終稿の全文画像は `tmp/zenn-preview/final-desktop-full.jpg`（1857×10233）に保存した。
タイトルと導入、バージョン表、図、演習、補足を開いた状態、参考文献の近景も同じフォルダーにある。
最終の表示 QA 記録は `tmp/zenn-preview/final-qa.md` に保存した。
root でも図・演習・参考文献の画像を確認し、Codex のブラウザに最終稿を表示した。
サイドバーを畳み、記事を読みやすい状態でタブを保持している。

390px 幅では、現在の CLI の editor wrapper が最小幅を持つため、ページが画面幅を超える。
これはローカル CLI の表示上の制約であり、公開済み Zenn のモバイル表示を確認した結果ではない。
今回の目的はローカルでの全文確認であり、CLI の更新や記事のための CSS 改変は行わなかった。

## 管理状態

本文と Zenn 用原稿の本文・タイトルが一致し、Zenn 用 frontmatter は `published: false` であることを確認した。
Zenn リポジトリの既存の Jest 記事は SHA-256 が不変で、その他の既存変更も保持した。
書き換え前の本文と Zenn 原稿は `tmp/article-review-start/` に保存した。

commit・push・Zenn への公開はしていない。
サンプルリポジトリが PRIVATE である点は前回と同じで、将来の記事公開前に読者への提供方法を決める必要がある。

## ブラウザコメント5点の反映

- TypeSpec の2つのコード例は、表示用の言語指定を `typescript` に変更した。コードの内容は不変。
- 入力検証の長い段落を、導入1文と3つの箇条書きへ整理した。
- AI エージェントへの依頼例の引用を削除した。
- AI 節を短い導入、3つの箇条書き、検証範囲の補足へ圧縮した。

文章レビューで、実行した経路と条件への限定、TypeSpec の差分レビュー、認証認可と業務テストの別途確認が残っていることを確認した。
ローカルプレビューの DOM と computed style で、2つのコードブロックにそれぞれ34・24個の色付け用 span と5種類の色があることを確認した。
入力検証と AI 節のリスト項目は各3つ、blockquote は0個だった。
Zenn 用原稿と本文の一致、`published: false`、`git diff --check` の成功も確認した。
今回の変更は記事の文章と表示指定のみで、アプリコードとテストは変更していない。
1025×1086 の幅でもモデル・HTTP 操作・短縮した AI 節を確認し、console の error と warn は0件だった。
新しい近景画像は `tmp/zenn-preview/comments-models.jpg`、`comments-operation.jpg`、`comments-ai.jpg`、全文画像は `comments-full-desktop.jpg` に保存した。
