# ADR（Architecture Decision Record）

技術的な判断を1件につき1ファイルで記録する。

## 書き方

- ファイル名は `連番-内容.md`。連番は欠番にせず、増やす一方にする
- 書いたADRは書き直さない。判断が変わったら、古いADRの状態を「廃止（NNNNに置き換え）」にして、新しいADRを足す
- 形式は [template.md](template.md) を使う

## 一覧

| 番号 | 判断 | 状態 |
| --- | --- | --- |
| [0000](0000-record-decisions-as-adr.md) | 技術的な判断をADRで記録する | 採用 |
| [0001](0001-separate-frontend-and-api.md) | フロントとAPIを分離する | 採用 |
| [0002](0002-frontend-tanstack-start.md) | フロントにTanStack Startを使う | 採用 |
| [0003](0003-api-in-go.md) | APIをGoで書く | 採用 |
| [0004](0004-database-postgresql.md) | DBにPostgreSQLを使う | 採用 |
| [0005](0005-japanese-search-pg-bigm.md) | 日本語の全文検索にpg_bigmを使う | 採用 |
| [0006](0006-keyword-search-only.md) | 検索はキーワード検索だけで始める | 採用 |
| [0007](0007-hashtags-for-categories.md) | カテゴリ分けにハッシュタグを使う | 採用 |
| [0008](0008-ranking-signals.md) | ランキングでリプライと引用を加点しない | 採用 |
| [0009](0009-report-triage-with-llm.md) | 通報はLLMで振り分け、最終判断は人がする | 採用 |
| [0010](0010-ranking-and-recommendation-roles.md) | ランキングの画面をおすすめとは別に持ち、役割を分ける | 採用 |
| [0011](0011-background-jobs-river.md) | 非同期のジョブと定期実行にRiverを使う | 採用 |
| [0012](0012-recommendation-thompson-sampling.md) | おすすめはトンプソン・サンプリングで並べる | 採用（一部を0013で変更） |
| [0013](0013-measure-reaction-rate-within-interested-users.md) | おすすめの反応率は、関心のある人の中で測る | 採用 |

## 未決（ADRにする前の論点）

- ホスティング（開発はローカル。公開先は未決）
- ログインの方式（Googleを先行させるか、Xも同時に入れるか）
- いいねとブクマの公開範囲
- 投稿の文字数の上限
