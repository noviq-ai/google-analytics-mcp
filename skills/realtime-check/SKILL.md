# Realtime Traffic Check

Google Analytics 4 のリアルタイムデータを取得して現在のサイト状況を確認するスキルです。

## 使い方

`/realtime-check` を実行すると、現在アクティブなユーザー数と参照元・ページ別の内訳を表示します。

## 手順

1. `get_account_summaries` でプロパティIDを取得
2. `run_realtime_report` で以下を実行:

### レポート1: 参照元別アクティブユーザー
- dimensions: `["unifiedScreenName", "firstUserMedium"]`
- metrics: `["activeUsers"]`
- limit: 20

### レポート2: ページ別アクティブユーザー
- dimensions: `["unifiedScreenName"]`
- metrics: `["activeUsers"]`
- limit: 10

3. 結果を以下の形式で表示:

**現在のアクティブユーザー: XX人**

| 参照元 | ユーザー数 |
|---|---|

| 閲覧中のページ | ユーザー数 |
|---|---|

4. 通常時と比べて異常なトラフィックがある場合はコメントを追加する
