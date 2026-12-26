---
title: "SQSのメッセージを500件ずつまとめて処理するRubyGem「sqs_bulk_consumer」を作った"
emoji: "📦"
type: "tech" # tech: 技術記事 / idea: アイデア
topics:
  - aws
  - sqs
  - ruby
  - rails
  - iot
published: false
publication_name: "fusic"
---

## はじめに

Amazon SQS(以下、SQS)は、1回の受信で最大10件までしかメッセージを返しません。
一方、受け取ったデータをDBに保存する処理では、数百件をまとめて1つのSQLで書き込みたいことがあります。

そこで、受信を繰り返して数百件を集め、1回の処理にまとめて渡すRubyGem「sqs_bulk_consumer」を作りました。

https://github.com/yuuu/sqs_bulk_consumer

![](/images/sqs-bulk-consumer/batch.png)

本記事では、作った背景、AWSでの構成例、使い方、そしてShoryukenとの比較結果を紹介します。

## 作った背景

きっかけは、IoTシステムのテンプレートを作っていたことです。
多数のデバイスが送るデータをAWS IoT CoreとSQSで受け、Ruby on RailsからPostgreSQLに書き込みます。

このような書き込みには、次の2つの要件があります。

- 1件ずつ `INSERT` するのではなく、まとめて書き込んで効率を上げたい
- 通信障害から復旧したデバイスが溜めていたデータを一斉に送ってきても、DBに届く勢いは抑えたい

RubyのSQSクライアントといえば [Shoryuken](https://github.com/ruby-shoryuken/shoryuken) が定番で、私自身も使ってきました。

https://zenn.dev/fusic/articles/performance-issue-after-rubygems-update-shoryuken

Shoryukenにも `batch: true` というオプションがありますが、まとめて渡せるのは標準では10件までです。
そこで、10件を超えてまとめる用途だけに絞ったgemを作ることにしました。

## できること

- 件数・サイズ・時間のどれかが上限に達するまで、メッセージを溜める
- 処理の間隔を空け、DBに流れる量に上限をかける
- 処理に成功したメッセージだけを、キューから削除する
- 不正なデータが混ざったら、バッチを分割して残りを保存する
- DBが止まっている間は、受信も止める
- 停止の合図を受けたら、処理中のバッチを終えてから止まる

## AWSでの構成例

IoTデータをRDSに書き込む場合の構成です。
デバイスとDBの間にSQSを置き、ECSで動かすコンシューマーがメッセージを集めます。

![AWS構成図。IoT CoreからSQSに入ったメッセージを、ECS上のsqs_bulk_consumerがまとめてRDSに保存する](/images/sqs-bulk-consumer/architecture.png)

データが急に増えても、増えた分はSQSに溜まり、RDSへの書き込みは決めた上限の範囲に収まります。
CloudWatchアラームによるタスク数の増減と、デッドレターキュー(以下、DLQ)への移動は、gemではなくAWS側で設定します。

入り口はIoT Coreでなくても構いません。
SQSの標準キューに入るデータなら、同じ形で使えます。

キューと権限は、Terraformなら次のように設定します。

```hcl:sqs.tf(抜粋)
resource "aws_sqs_queue" "dlq" {
  name                      = "telemetry-dlq"
  message_retention_seconds = 1209600 # 14日
}

resource "aws_sqs_queue" "telemetry" {
  name                       = "telemetry"
  message_retention_seconds  = 1209600
  visibility_timeout_seconds = 120

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 5
  })
}

# ECSのタスクロールに付ける権限
data "aws_iam_policy_document" "consumer" {
  statement {
    actions   = ["sqs:ReceiveMessage", "sqs:DeleteMessage"]
    resources = [aws_sqs_queue.telemetry.arn]
  }
}
```

:::message alert
DLQは必ず設定してください。
設定しないと、処理できないメッセージが保持期間の終わりまで再配信され続けます。
:::

## 使い方

Ruby 3.2以上で使えます。
依存するgemは `aws-sdk-sqs` だけなので、Railsがなくても動きます。

```ruby:Gemfile
gem "sqs_bulk_consumer"
```

まず、バッチを受け取るハンドラーを書きます。

```ruby:app/models/telemetry_handler.rb
class TelemetryHandler
  # データが原因の例外だけを並べる
  DATA_ERRORS = [
    JSON::ParserError, KeyError, ActiveRecord::NotNullViolation
  ].freeze

  def call(batch)
    rejected = batch.ack_each_slice(on: DATA_ERRORS) do |messages|
      save(messages)
    end
    rejected.each { |m| Rails.logger.warn("保存できないデータ: #{m.id}") }
  end

  private

  def save(messages)
    rows = messages.map do |m|
      data = JSON.parse(m.body)
      {
        message_id: m.id,
        device_id: data.fetch("device_id"),
        temperature: data.fetch("temperature")
      }
    end
    Telemetry.insert_all(rows)
  end
end
```

ブロックの処理が成功すると、gemがそのメッセージに「処理済み」の印を付けます(`ack`)。
キューから削除するのは `ack` されたメッセージだけで、残りはSQSが再配信します。

次に、コンシューマーを起動するスクリプトを用意します。

```ruby:bin/ingest
#!/usr/bin/env ruby
require_relative "../config/environment"

SqsBulkConsumer::Consumer.new(
  queue_url: ENV.fetch("INGEST_QUEUE_URL"),
  handler: TelemetryHandler.new,
  ready_check: -> { ActiveRecord::Base.connection.select_value("SELECT 1") },
  instrumenter: ActiveSupport::Notifications,
  logger: Rails.logger
).run
```

あとは、ECSのコンテナの起動コマンドに `bin/ingest` を指定すれば動きます。

### 重複への対応

SQSの標準キューでは、同じメッセージが複数回届くことがあります。
上の例では、SQSのメッセージIDを一緒に保存し、ユニークインデックスで重複を防いでいます。
`insert_all` は、重複した行を飛ばして残りを保存してくれます。

```ruby:マイグレーション
create_table :telemetries do |t|
  t.string :message_id, null: false, index: { unique: true }
  t.string :device_id, null: false
  t.float :temperature, null: false
  t.timestamps
end
```

:::message
この方法で防げるのは、SQSによる再配信だけです。
デバイスが同じデータを送り直すとメッセージIDが変わるので、その可能性があるならデバイス側で付けたIDを使ってください。
:::

## 仕組み

1つのプロセスが、次の流れを繰り返します。
並列度を上げたいときは、プロセスを増やします。

![1周の流れ。届くのを待つ、溜める、ハンドラー、削除、の順に進む](/images/sqs-bulk-consumer/cycle.png)
*図の長さは、実際の時間の比率とは異なります*

受信にはロングポーリングを使うので、空のキューに短い間隔で問い合わせ続けることはありません。

1プロセスが1秒間に渡す件数の上限は、`batch_size ÷ min_interval` で決まります。
初期値では500件 ÷ 0.5秒で、毎秒1,000件です。
これにプロセス数を掛けた値が、DBが受ける量の上限になります。
ただし、500件を集めるにはSQSと少なくとも50回通信するため、実際の速度は通信時間にも左右されます。

主な設定は次の通りです。

| 項目 | 初期値 | 内容 |
| --- | ---: | --- |
| `batch_size` | 500件 | 1バッチの最大件数 |
| `max_batch_bytes` | 20 MB | 本文の合計がこのサイズに達したら、溜めるのをやめる |
| `window` | 2秒 | 最初の1件が届いてから溜める時間 |
| `min_interval` | 0.5秒 | ハンドラーを呼ぶ最短の間隔 |
| `wait_time` | 20秒 | キューが空のときに待つ時間(ロングポーリング) |
| `visibility_timeout` | 120秒 | 受信したメッセージを、ほかのプロセスから隠す時間 |

すべての設定は [README](https://github.com/yuuu/sqs_bulk_consumer#configuration) にあります。

## 失敗したときの動作

### 不正なデータが混ざったとき

まとめて保存すると、1件の不正なデータのために全件が失敗してしまいます。
`ack_each_slice` は、`on` に指定した例外が出るとバッチを半分に分けてやり直し、保存できた分だけを `ack` します。

![8件のうち1件が不正な場合の分割の様子](/images/sqs-bulk-consumer/split.png)
*塗りつぶしは保存できたまとまり、枠線は失敗したまとまり、オレンジは不正な1件*

500件に1件だけ混ざった場合は、17〜19回の呼び出しで残りの499件を保存できます。
残った1件は再配信され、キューに設定した回数を超えるとDLQに移ります。

使うときの注意点は2つです。

- ブロックの中は、全部成功するか、全部失敗するかのどちらかにします。複数のSQLを実行するなら、トランザクションで囲みます
- `on` には、データが原因の例外だけを指定します。DBの接続断を含めると、分割しても直らない再試行が増えます

### DBが止まったとき

DBの停止中に受信を続けると、正しいデータまで受信回数を使い切り、DLQに移ってしまいます。

`ready_check` に確認処理を渡しておくと、例外が出ている間は受信しません。
確認の間隔は2秒から始めて、失敗が続くたびに2倍にし、30秒で止めます。

### デプロイで止めるとき

ECSがタスクを止めるときに送る `TERM` を受けると、処理中のバッチの保存と削除を終えてから止まります。

止まるまでには、最長で `wait_time` とハンドラーの処理時間がかかります。
ECSの `stopTimeout` は、それより長くしておきます。

## Shoryukenと比較する

同じ1,000件を、同じ保存処理でPostgreSQLに書き込んで比べました。
Shoryukenは初期設定と同じ25並列、sqs_bulk_consumerは1並列です。

| 1,000件あたり | Shoryuken<br>1件ずつ | Shoryuken<br>10件ずつ | sqs_bulk_consumer<br>500件ずつ |
| --- | ---: | ---: | ---: |
| `INSERT` の回数 | 1,000回 | 102回 | **2回** |
| `INSERT` の実行時間の合計 | 39ミリ秒 | 13ミリ秒 | **7ミリ秒** |
| ディスクへの同期(WAL) | 691回 | 102回 | **2回** |
| 最大DB接続数 | 21 | 3 | **1** |
| SQSへのリクエスト | 1,119回 | 207回 | **202回** |
| 処理時間 | 3.6秒 | **2.7秒** | 3.4秒 |

:::details 測定条件
- 3回測った中央値です
- SQSは東京リージョンの実物、DBは手元のPostgreSQL 17、クライアントは手元のPCです
- バージョンは、Shoryuken 7.0.4、sqs_bulk_consumer 0.1.1、Ruby 4.0です
- Shoryukenは、余分なリクエストを減らす `cache_visibility_timeout` を有効にしています
:::

結果をまとめると、次の通りです。

- **DBへの負荷は大きく減りました。** `INSERT` もディスクへの同期も2回で済み、使ったDB接続は1本だけです
- **SQSの料金は、10件ずつ処理する場合とほぼ変わりません。** 受信も削除も、APIの上限が1回10件だからです
- **速さでは、並列で動くShoryukenの10件ずつが上回りました。** ただし、この測定ではDBとの通信時間がほとんどかかりません。離れた場所にあるDBでは、書き込み回数の多い方式ほど待ち時間の影響を受けます

つまり、このgemが役立つのは、速さやSQSの料金ではなく、**DBへの書き込み回数と接続数を抑えたいとき**です。

### どれを選ぶか

用途を絞ったgemなので、多くの場合はほかの選択肢のほうが合います。

| 選択肢 | 1回に渡す件数 | 向いている場面 |
| --- | --- | --- |
| sqs_bulk_consumer | 初期値500件(変更できる) | Railsのモデルを使い、数百件ずつDBに書く |
| [Shoryuken](https://github.com/ruby-shoryuken/shoryuken/wiki/Worker-options) | 標準では最大10件 | 1件ずつの処理やActive Job |
| [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) | 標準キューで最大10,000件、かつ6 MBまで | 常駐プロセスを持ちたくない |

また、sqs_bulk_consumerは次のことには対応していません。

- FIFOキューと順序の保証
- 重複の排除(ハンドラー側で対応します)
- Active Jobのアダプター
- `visibility_timeout` の自動延長(80%を超えたら警告します)

## まとめ

SQSのメッセージを数百件ずつまとめて処理するRubyGem「sqs_bulk_consumer」を紹介しました。
1,000件の保存が2回の `INSERT` で済むので、IoTのように小さなデータが大量に届くシステムで、DBの負荷を抑えるのに役立ちます。

公開したばかりで、本番での運用実績はまだありません。
設定項目や初期値は、今後変わる可能性があります。

試してみた感想やIssue、Starをいただけると励みになります。

https://github.com/yuuu/sqs_bulk_consumer

https://rubygems.org/gems/sqs_bulk_consumer
