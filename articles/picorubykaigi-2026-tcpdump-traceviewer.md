---
title: "PicoRubyKaigi 2026 Assembleで紹介しきれなかったmrbgem - tcpdump & traceviewer"
emoji: "💎"
type: "tech" # tech: 技術記事 / idea: アイデア
topics:
  - Ruby
  - PicoRuby
  - tcpdump
published: true
published_at: "2026-12-19 00:00"
publication_name: "fusic"
---

:::message
この記事は [mrubyファミリ (組み込み向け軽量Ruby) Advent Calendar 2026](https://qiita.com/advent-calendar/2026/mruby-family) の19日目の記事です。
:::

私は [PicoRuby](https://github.com/picoruby/picoruby) をESP32で動かせるようにするためのプロジェクトである [R2P2-ESP32](https://github.com/picoruby/R2P2-ESP32) を開発しています。
先日開催された [PicoRubyKaigi 2026 Assemble](https://picorubykaigi.org/2026/) でも、PicoRubyのエコシステムについてお話しさせていただきました。

@[speakerdeck](22c7211e561e42d7b7b6e4d802b9a1d5)

さて、実は発表準備をする中で **息抜きがてら** 作ったmrbgemが2つほどあります。
どちらもエコシステムと言えなくもないネタで、発表時間に余裕があれば話すつもりだったのですが、実際そんな余裕はなくお蔵入りとなってしまいました。

そんなわけで、この記事でその2つのmrbgemをご紹介します。

##  picoruby-tcpdump

名前の通りマイコン上でtcpdumpをできるようにするmrbgemです。

https://github.com/yuuu/picoruby-tcpdump

![](/images/picorubykaigi-2026-tcpdump-traceviewer/tcpdump-overview.drawio.png)

### モチベーション

私は普段IoTシステムの開発に携わっており、マイコンデバイスをインターネットに接続する機会が多いです。
インターネット経由での通信に失敗する際など、マイコンデバイス側のデバッグをする際にどんなパケットをやり取りしているか知りたくなるものです。

そんな時にデバイス側でtcpdumpができると嬉しいなあと常々思っていたので、作ってみました。

### 使い方

`components/picoruby-esp32/build_config/xtensa-esp-picoruby.rb`(RISC-V系のチップなら `riscv-esp-picoruby.rb`)に、1行追加するのみです。

```ruby
conf.gem github: 'yuuu/picoruby-tcpdump'
```

あとはWi-Fiを有効にしてビルドし、実機に書き込みます。
gemを入れたファームウェアは起動した瞬間からキャプチャを始め、送受信したフレームは `/home/capture.pcap` に書き出されていきます。

もちろん、Rubyから設定を変えてキャプチャし直すこともできます。
今回は次のスクリプトで、NTPでの時刻合わせと `http://example.com` へのHTTPリクエストを記録してみました。

```ruby:td_demo.rb
require 'socket'
require 'net/ntp'

# フレーム全体(1514バイト)を記録する設定で、別ファイルにキャプチャし直す
Tcpdump.start(path: "/home/demo.pcap", snaplen: 1514, max_size: 256 * 1024)

Net::NTP.get("pool.ntp.org", 123, 10)
s = TCPSocket.new("example.com", 80)
s.write("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
begin
  s.read
rescue => e
  # サーバーが接続を閉じると read failed になることがある(受信自体はできている)
end
s.close

Tcpdump.stop  # キャプチャを止めて、RAM上に残っているフレームを書き出す
p Tcpdump.stats
# => {captured: 30, dropped: 0, bytes: 3249, written: 3753, ...}
```

キャプチャしたファイルは、PicoModemを使ってホストPCに取り出します。
R2P2-ESP32なら、デバイスがシェルのプロンプトにいる状態で次のコマンドを実行します。

```sh
rake "picomodem:get[/home/demo.pcap,demo.pcap]"
```

取り出した `demo.pcap` はただのpcapファイルなので、そのままWiresharkで開けます。

![](/images/picorubykaigi-2026-tcpdump-traceviewer/wireshark.png)

DNSでの名前解決、NTPのやり取り、TCPの3ウェイハンドシェイク、`GET /` と `200 OK`、そしてFINで接続を閉じるまでの流れが、マイコン側から見たままの形で確認できます。

### 実装上の工夫ポイント

アイデアだけ渡してほぼClaude Codeに実装させたものなのですが、出来上がったコードを見て面白いと思ったポイントを紹介します。

#### lwIPのネットワークインターフェースの関数ポインタを差し替える

実装にあたり、ESP32のWi-Fiドライバやネットワークスタック(lwIP)自体には手を入れていません。

lwIPのネットワークインターフェース(`struct netif`)は、受信時に呼ぶ `input` と、送信時に呼ぶ `linkoutput` という関数ポインタを持っています。
これを、フレームをコピーしてから元の関数を呼ぶラッパーに差し替えるだけで、送受信の両方を捕まえています。

https://github.com/yuuu/picoruby-tcpdump/blob/126223ca1ad9981cfa1c76634f13ab9acc7a7b0b/ports/lwip/tcpdump_lwip.c#L76-L83

lwIPを使っている環境なら共通で使えるので、ESP32のWi-Fiに加えて、RP2040(Raspberry Pi Pico W)のCYW43やQEMUのEthernetにも同じコードで対応できる設計になっています。
後からWi-Fiを起動した場合でも、新しいインターフェースは200ms程度で見つけてフックしてくれます。

#### pcapのレコードをリングバッファに書き込む

フックはWi-FiドライバのタスクやlwIPのtcpipスレッドから呼ばれるので、ここでフラッシュメモリに書き込むと通信全体が詰まってしまいます。
そこで、フックではフレームをRAM上のリングバッファにコピーするだけにして、ファイルへの書き出しはRuby側のバックグラウンドタスク(`Task`)が数秒おきにまとめて行います。

このリングバッファは、固定長の要素を並べるのではなく、pcapファイルのレコードをそのままの形で詰め込むバイトバッファです。
1つのレコードは、16バイトのレコードヘッダ(タイムスタンプの秒・マイクロ秒、記録した長さ、元のフレーム長)と、フレームの先頭 `snaplen` バイトで構成されます。

![](/images/picorubykaigi-2026-tcpdump-traceviewer/pcap-ring-buffer.drawio.png)

フレームの長さはまちまちなので、レコードも可変長です。
バッファの末尾をまたぐレコードは、`memcpy` を2回に分けて前後に書き込みます。

https://github.com/yuuu/picoruby-tcpdump/blob/126223ca1ad9981cfa1c76634f13ab9acc7a7b0b/src/ring.c#L176-L198

最初からpcapの形式で積んでいるので、書き出す側は中身を解釈せず、バイト列をそのままファイルに追記するだけで済みます。

#### 再起動前のキャプチャを残す

キャプチャを開始すると、既存の `capture.pcap` を `capture.prev.pcap` にリネームしてから新しいファイルを作ります。
デバイスがクラッシュして再起動しても、クラッシュ直前までのpcapファイルが残るので、「通信中に落ちた」ような不具合を調査するときに役立ちます。

### 今後の課題

実機で動かしてみて、ファイル経由でしか取り出せない点が課題と感じました。
具体的な実現方法はまだ検討中ですが、ホストPCにリアルタイムで流して、Wiresharkでライブキャプチャできると便利そうです。

##  picoruby-traceviewer

mrubyにおけるタスク実行やスケジューリングを実現する仕組みとして `mruby-task` があります。
これを使うとマイコン上で、複数のタスクがコンテキストを切り替えながら動作するのですが、その切り替わりを可視化するツールとして開発しました。

https://github.com/yuuu/picoruby-traceviewer

![](/images/picorubykaigi-2026-tcpdump-traceviewer/traceviewer-overview.drawio.png)

### モチベーション

### 使い方

R2P2-ESP32への組み込み方は `picoruby-tcpdump` と同じで、build_configに1行追加するのみです。

```ruby
conf.gem github: 'yuuu/picoruby-traceviewer'
```

`picoruby-tcpdump` と同じく、記録は起動直後から行われます。
タスクを使ったスクリプトを普通に動かすだけで、タスクの切り替わりが `/home/trace.bin` に記録されていきます。

今回は、gemに同梱しているサンプル(`example/tasks.rb`)を実機で動かしてみました。
キュー(`Task::Queue`)でデータを受け渡す `producer` と `consumer`、ひたすらループを回す `busy`、`Task.pass` で何度もCPUを譲る `spinner`(優先度130)、`sleep` を繰り返す `sleeper` の5つのタスクが動きます。

```ruby
TraceViewer.path = "/home/demo_trace.bin"  # 記録先を別ファイルに切り替え
TraceViewer.reset

# ... example/tasks.rb の内容 ...

TraceViewer.stop
TraceViewer.flush  # 残っているイベントを書き出す
p TraceViewer.stats
# => {recorded: 11449, dropped: 0, ...}
```

記録したファイルをPicoModemで取り出したら、ホストPCでリポジトリに同梱のツールを使ってHTMLに変換します。
このツールはCRubyでも、ホスト向けにビルドしたPicoRubyでも動きます。

```sh
rake "picomodem:get[/home/demo_trace.bin,demo_trace.bin]"
git clone https://github.com/yuuu/picoruby-traceviewer
ruby picoruby-traceviewer/tools/traceviewer.rb demo_trace.bin
# => wrote demo_trace.bin.html (9 tasks, 438 slices, 0 dropped)
```

生成されたHTMLをブラウザで開くと、こんな感じでタスクごとのタイムラインが表示されます。

![](/images/picorubykaigi-2026-tcpdump-traceviewer/traceviewer.png)

青が実行中、オレンジが実行可能だけど待たされている状態、緑が `sleep` やキュー待ちの状態です。
ズームやドラッグでの移動もでき、マウスを乗せると詳細が表示されます。

### 実装上の工夫ポイント

こちらも実装はClaude Codeにまかせています😅

#### mruby-taskにトレース用のフックを追加している

`mruby-task` には、もともと `mrb_task_set_scheduler_hook` というフックがあります。
このフックはスケジューラがタスクを選ぼうとしているタイミングで呼ばれるものですが、タスクのトレースはこれだけでは実現が難しいです。

そこで、タスクの生成・実行開始・実行終了・状態変化・解放を通知するトレースフックを `mruby-task` に追加するPRを作成しました。
このフックはすでにmruby本体に取り込まれています🎉

https://github.com/mruby/mruby/pull/7699

#### 1イベント8byteの固定長レコード

フックで取得したイベントは、8byteの固定長レコードでRAM上のリングバッファに随時格納していきます。

https://github.com/yuuu/picoruby-traceviewer/blob/c9ce8dfc9116e5bd067a0fd94c60ee697e107841/include/traceviewer.h#L25-L42

タイムスタンプはマイクロ秒単位ですが、下位32bitしか持たないようにすることでレコードを小さく抑えています。
これだけだと約71分でオーバーフローしてしまうので、上位bitを含む `SYNC` レコードを定期的に挟んでおき、読み出時に「直前のレコードの時刻に一番近い値」を計算するようにしています。
タスク名も、初めて見たタスクのときだけ `NAME` レコードとして書くことで、1イベントあたりのサイズを小さく抑えています。

#### HTMLをビューワーとする

ホスト側のツールは、外部のライブラリを一切使わない、1枚で完結したHTMLを出力します。
ファイルを渡すだけで誰でも見られるので、Issueに添付して「こういう挙動になっています」と共有するのにも便利です。

### 今後の課題

次のような点が課題だと思っています。

- 書き出しのオーバーヘッドが大きい
  今回の計測では、約2.7秒の実行のうち31%が書き出しタスクに使われていました(1回あたり最大170ms)。
  フラッシュメモリへの書き込みが重いことが原因と見ており、リングバッファがオーバーフローする直前に書き出すと改善しそうです。
- tick割り込みによる起床が記録されない
  `sleep` の終了など、tick割り込みでタスクが起こされたタイミングは記録していません。
  そのため、ビュワー上の待ち状態は実際に起きた時刻ではなく、次に実行されるまで続いて見えます。

## まとめ

2026年、生成AIの高性能化によって「コードを書く機会がほとんどなくなった」「自分はいずれ淘汰されるのではないか」「またセキュリティ対策しないと」など、いろいろなことを考えさせられた激動の年だったなと思います。

一方で、このようにアイデアをすぐ形にできたり、トライアンドエラーのコストが下がったりといった恩恵も得られているのは確かです。
こうしたアイデアの芽を大事にしつつ、RubyやPicoRubyというエコシステムを、引き続き育てていきたいですね🌱
