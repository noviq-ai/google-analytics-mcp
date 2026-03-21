# GA4 Performance Report

Google Analytics 4 のパフォーマンスレポートを生成するスキルです。トラフィック・エンゲージメント・コンバージョンの概況を把握できます。

## 使い方

`/ga4-report` を実行すると、直近30日間のサマリーレポートを生成します。期間を指定することもできます。

例:
- `/ga4-report`
- `/ga4-report 先週`
- `/ga4-report 2024-01-01 から 2024-01-31`

## 手順

1. `get_account_summaries` でプロパティIDを取得
2. 以下の3つのレポートを `run_report` で実行:

### レポート1: チャネル別トラフィック概況
- dimensions: `["sessionDefaultChannelGroup"]`
- metrics: `["sessions", "activeUsers", "newUsers", "engagementRate", "conversions", "totalRevenue"]`
- date_ranges: 指定期間（デフォルト: 直近30日）

### レポート2: デバイス別セッション
- dimensions: `["deviceCategory"]`
- metrics: `["sessions", "bounceRate", "averageSessionDuration", "conversions"]`

### レポート3: 上位ランディングページ（TOP10）
- dimensions: `["landingPage"]`
- metrics: `["sessions", "engagementRate", "conversions"]`
- limit: 10

3. 結果を以下の形式でまとめる:

**全体サマリー**（前期比較付き）
| 指標 | 今期 | 前期 | 増減 |
|---|---|---|---|

**チャネル別・デバイス別の表**

**インサイトと改善提案**

## 注意
- 前期比較は `date_ranges` に2つの期間を指定することで取得できます
- `totalRevenue` が0の場合はeコマース未設定の可能性があります
