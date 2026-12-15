---
title: "Spinelでロボットを作る：ESP32向けプラットフォーム「espinel」とSLAMローバー"
emoji: "🤖"
type: "tech" # tech: 技術記事 / idea: アイデア
topics:
  - Ruby
  - ESP32
  - SLAM
  - Spinel
published: false
---

https://www.youtube.com/watch?v=UodOtrwFjfA

## はじめに

「いつかRubyでロボットを作ってみたい」

私自身、長年そう考えていました。
しかし、Rubyという言語はCやRustに比べるとどうしてもリアルタイム性という観点で不利です。
この点は、ロボット制御はもちろん、組込みシステムのプログラミング全般においてRubyを使う際の課題として常に立ちはだかっています。

そんな中、 [RubyKaigi 2026](https://rubykaigi.org/2026/) の [Matz Keynote](https://rubykaigi.org/2026/presentations/yukihiro_matz.html) で [Spinel](https://github.com/matz/spinel) が発表されました。
SpinelはRubyで書かれたプログラムをC言語に変換するAOTコンパイラです。

これを使えばロボット制御もRubyで行えるはず、ということで今回SLAMローバーを開発しました。

## esp32-rover

冒頭の動画のように、障害物を回避しながら、あらかじめ設定したゴールに向かって自動で走るローバーです。

https://github.com/yuuu/esp32-rover

このリポジトリには、ハードウェアとソフトウェア（ファームウェア）の両方が含まれています。

- フレーム：CADデータを公開しているので、お手元の3Dプリンタで印刷できます
- 基板：KiCadのプロジェクトなので、[JLCPCB](https://jlcpcb.com/jp) などへ発注して製造できます
- ファームウェア：お手元のPCでビルドして書き込めます

## 部品構成

主な部品は次のとおりです。

| 用途 | 部品 | 数量 | 購入先 |
| --- | --- | ---: | --- |
| マイコン | Seeed Studio XIAO ESP32-S3 | 1 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g118078/) |
| モータードライバ | 東芝 TC78H653FTG（IN/INモードで使用） | 1 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g114746/) |
| モーター | MERCURY MG12A06E-060310-50（6V、ギア比1:50、7PPRエンコーダ付き） | 2 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g130984/) |
| タイヤ | FEETECH FS90R-W のゴムタイヤ（Φ60、ホイールは3Dプリント） | 2 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g113207/) |
| LiDAR | YDLIDAR X2 | 1 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g117302/) |
| 電池ボックス | COMF BH-363-1B（単3×6本） | 1 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g110611/) |
| 三端子レギュレータ | ROHM BA50DD0T（低損失、5V 2A。モーター電源VM用） | 1 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g130253/) |
| キャスター | Φ12mm ボール（ホルダーは3Dプリント） | 2 | [Amazon](https://www.amazon.co.jp/dp/B00IWFMNSM) |

## フレーム

![Rubyで生成したフレームのモデル（青が3Dプリント部品）](/images/esp32-rover-espinel/frame.png)

フレームはすべて3Dプリントです。直径130mmの円形デッキを3段に重ねていて、高さは約141mmです。

フレームのモデルと印刷用のSTLは、Rubyのスクリプト（`cad/frame.rb`）で生成しています。
モデリングには、自作のRubyGemである [freecad-rb](https://github.com/yuuu/freecad-rb) を使っています。

```sh
cd cad && bundle install
bundle exec ruby frame.rb      # cad/frame.FCStd と cad/stl/*.stl を出力
```

寸法はすべて、スクリプト冒頭に名前付きの定数として並べています。

```ruby
BODY_D = 130.0            # round deck diameter
PLATE_T = 3.0
BASE_Z = 10.0             # ground clearance of the base bottom
AXLE_Z = WHEEL_D / 2      # axle height 30
```

デッキの高さなども、部品の寸法から計算で決めています。たとえばミッドデッキの高さは、電池ボックスの高さ、電池が滑り落ちないための後ろ壁、配線の逃げなどを足し合わせたものです。

```ruby
MID_Z = BASE_Z + PLATE_T + BAT_H + BAT_REAR_WALL_H + BAT_LIFT_CLR + MOTOR_CABLE_CLR   # mid deck bottom (=51)
```

このように書いておくと、部品を変えて寸法が1つ変わっても、関係する部分が連動して変わります。
Rubyのソースコードなので、Claude Codeで編集できますし、変更の差分もgitで追いやすいです。

### 印刷する部品

`cad/stl/` には次のSTLが出力されます。
どの部品も平らな面を下にした印刷向きで出力しています。

| ファイル | 内容 |
| --- | --- |
| `Base_Plate.stl` | ベース（モーターの受け、電池のトレイ、キャスターの座） |
| `Mid_Deck.stl` | ミッドデッキ |
| `Top_Deck.stl` | トップデッキ |
| `Wheel_x2.stl` | ホイール（FS90R-W のゴムタイヤをはめる） |
| `Caster_x2.stl` | キャスターのボールホルダー |
| `Basket.stl` | 前方に取り付ける小物入れ |
| `Stand.stl` | 書き込み時に車体を浮かせておく台 |

デッキ間の支柱はデッキと一体で印刷し、M3のタッピングねじで留めます。

### 工夫した点: テストピースで寸法調整

印刷物のはめあいは実際に印刷してみないと分かりません。
とはいえ、全体を何度も印刷し直すのは大変です。
そこで `cad/test_fit.rb` で、フレームの形状から必要な部分だけを切り出した小さなテストピースを作れるようにしています。

| テストピース | 確認すること |
| --- | --- |
| `TestFit_Motor` | モーターの受け部分 |
| `TestFit_LiDAR` | LiDARの脚の位置と穴 |
| `TestFit_Bore` | ホイールのDカット穴のクリアランス（数種類を並べて印刷） |
| `TestFit_Caster` | キャスターのボールの座とねじ穴 |
| `TestFit_Clip` | 小物入れのクリップの開口幅（数種類を並べて印刷） |

たとえば `TestFit_Bore` は、ホイールと同じDカット穴のボスを、クリアランスを変えて4つ並べたものです（0.35 / 0.4 / 0.45 / 0.5mm）。
ボスの手前にある点の数で、どのクリアランスかを見分けられるようにしています。

![TestFit_Bore：クリアランス違いのDカット穴を並べたテストピース](/images/esp32-rover-espinel/testfit-bore.png)

試した結果は、定数とコメントに残しています。

```ruby
BORE_CLR = 0.33           # D-cut bore clearance (diameter and flat). TestFit_Bore: 0.3 was tight, 0.35 was just right
BALL_CLR = 0.4            # ball clearance in the holder (radius). 0.2 was too tight to roll
```

## 基板

![KiCadで設計したメイン基板（3Dビューア）](/images/esp32-rover-espinel/pcb.png)

マイコン、モータードライバ、電源をまとめたメイン基板を KiCad で設計しました。
60×60mmの2層基板で、部品はすべてスルーホールです。
四隅のM3穴は50mmピッチで、ミッドデッキに固定します。

### ピン割り当て

XIAO ESP32-S3 のピン割り当ては次のとおりです。

| XIAOのピン | GPIO | 接続先 |
| --- | --- | --- |
| D0 / D1 | GPIO1 / GPIO2 | モータードライバ IN1 / IN2（モーターA） |
| D2 / D3 | GPIO3 / GPIO4 | モータードライバ IN3 / IN4（モーターB） |
| D4 / D5 | GPIO5 / GPIO6 | エンコーダA のA相 / B相（J2） |
| D8 / D9 | GPIO7 / GPIO8 | エンコーダB のA相 / B相（J4） |
| D7 | GPIO44 | LiDARのTX（J6） |
| D10 | GPIO9 | LiDARのM_CTR（J6） |

モータードライバは MODE を GND につないで IN/IN モードで使い、STBY は3.3Vに固定しています。
IN/IN モードでは、2本の入力ピンにPWMを入れることで正転・逆転・ブレーキを切り替えられます。

モーター用のねじ端子（J1, J3）は3極で、モーター出力2本に加えて、エンコーダ用の3.3Vも出しています。
エンコーダのA相・B相とGNDは、もう一方の端子（J2, J4）でつなぎます。

LiDAR（YDLIDAR X2）は送信専用なので、XIAOはLiDARのTXだけを受信しています。
M_CTR（回転速度の制御）もXIAOにつないでいますが、今は使わずに既定の回転速度で動かしています。

### 参考にしたもの

基板を自作したのは今回が初めてです。
入門にあたり、こちらの本を参考にさせていただきました。

https://kosakalab.booth.pm/items/8151716

また、KiCadはMCPでAIと連携することもでき、こちらのプラグインを活用しました。

https://github.com/Orchis-ai-LLC/Konnect-EDA

## ファームウェア

### espinel

ファームウェアは、私が開発した espinel というプラットフォームの上で動かしています。
espinelは、[Spinel](https://github.com/matz/spinel) を使ってESP32のファームウェアをRubyで開発するためのプラットフォームです。
ESP-IDF上で動くランタイムとライブラリ、ビルドや書き込みを行うCLIをまとめて提供しています。

https://github.com/yuuu/espinel

ちなみに、読み方は「いーえすぴねる」です。

### espinelの使い方

espinelはRubyGemとして提供しています。
まずはRubyGemをインストールして、プロジェクトを作成します。

```sh
$ gem install espinel
$ espinel new hello --example hello
$ cd hello
```

続いてESP32-S3向けにビルドして書き込むと、実機の上でHello, worldプログラムが動きます。

```sh
$ espinel set-target esp32s3
$ espinel build
$ espinel flash
$ espinel monitor

1: Hello, ESP32-S3!
2: Hello, ESP32-S3!
3: Hello, ESP32-S3!
ruby     ***
spinel   **
esp32    *
xiao     *
primes below 50: 2 3 5 7 11 13 17 19 23 29 31 37 41 43 47
rescued: invalid value for Integer(): "forty-two"
heap  [####----------------]  59.0K / 327.8K used, 264.8K free (largest block 212.0K, least free 264.8K)
stack [##------------------]   3.9K /  32.0K used, peak   8.5K, SystemStackError at  26.0K
gc      7.9K counted, next collection at  32.0K, 0 collections (0 full)
spinel_main returned 0 (stack left 24056 bytes, free heap 270220 bytes)
```

このとき動いているソースコードは次のとおりで、まさしくRubyです。

```ruby:main.rb
require "memory"

class Greeter
  def initialize(name)
    @name = name
  end

  def greet(times)
    times.times.map { |i| "#{i + 1}: Hello, #{@name}!" }
  end
end

puts Greeter.new("ESP32-S3").greet(3)

words = %w[ruby spinel esp32 ruby xiao spinel ruby]
tally = words.tally.to_a.sort_by { |word, n| [-n, word] }
tally.each { |word, n| puts "#{word.ljust(8)} #{"*" * n}" }

primes = (2..50).select { |n| (2..Math.sqrt(n)).none? { |d| (n % d).zero? } }
puts "primes below 50: #{primes.join(" ")}"

begin
  Integer("forty-two")
rescue ArgumentError => e
  puts "rescued: #{e.message}"
end

puts Memory.report
```

### PicoRubyとの違い

私は [PicoRuby](https://github.com/picoruby/picoruby) にもコントリビュートしており、[R2P2-ESP32](https://github.com/picoruby/R2P2-ESP32) というプラットフォームの開発もしています。
そこで、それらとの違いにも触れておきます。

espinelはPicoRubyを置き換えるものではありません。具体的には次のような点で異なります。

- マイコン上でRubyプログラムをコンパイルする仕組みがありません。そのため、PicoRubyのようにマイコン上で `irb` を実行することはできません。
- 現時点では、ESP32（動作確認済みはESP32-S3）専用です。他のマイコンへの対応も構想していますが、まだ実装に至っていません。
- mrubyやPicoRubyのエコシステムであるmrbgemは利用できません。

こうした利便性や柔軟性と引き換えに、espinelはメモリ使用量の少なさと処理の速さを提供します。

## SLAMローバーの開発

ここまでがSLAMローバーの土台です。
ここからは、この土台の上でSLAMローバーとして動かすためのプログラムを作っていきます。

### 自己位置推定

まずはモーターのエンコーダ値を読み取ることで、ローバーが自分の向いている方向や進んだ距離を把握できる状態にします。
エンコーダの読み取りは、ESP32-S3に搭載されている [Pulse Counter](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/pcnt.html) というモジュールを活用しています。

このモジュールをRubyのクラスとして使えるよう、spinパッケージを作成しました。

https://github.com/yuuu/espinel/tree/main/packages/pulse_counter

`PulseCounter` クラスでモーターの回転数を取得し、そこから向いている方向と進んだ距離を計算しています。
該当するソースコードはこのあたりです。

https://github.com/yuuu/esp32-rover/blob/ba70a388404c83129fba7f128500bf7b1b5b3893/firmware/ruby/packages/rover/drive.rb#L57-L64

一昔前は、自己位置推定を正確に行うためのチューニングがそれなりに大変でした。
今回はCADデータを読み込ませながらClaude Codeに実装させることができ、非常に楽でした。

### LiDARによる周囲の検知

自己位置の推定ができたら、次は周囲の状況を検知できるようにします。
周囲の検知にはLiDARを使います。
LiDARはUARTで接続しているので、まずはUARTのspinパッケージを作成しました。

https://github.com/yuuu/espinel/tree/main/packages/uart

`UART` クラスでUART通信ができるようになったので、これをラップする形で `Lidar` クラスを実装しています。
UARTに届いた分だけを、待たずに読み込みます。

https://github.com/yuuu/esp32-rover/blob/ba70a388404c83129fba7f128500bf7b1b5b3893/firmware/ruby/packages/rover/lidar.rb#L19-L26

`Lidar` クラスで受信したバイト列は、そのまま `X2Parser` クラスに渡して解析しています。
ヘッダ `0xAA 0x55` を探して、1パケットずつ切り出しています。

https://github.com/yuuu/esp32-rover/blob/ba70a388404c83129fba7f128500bf7b1b5b3893/firmware/ruby/slam-standalone/slam/x2_parser.rb#L85-L113

### SLAM走行

#### SLAMの概要

SLAM走行で行っていることは、ざっくり次のとおりです。

1. 自己位置推定する
2. LiDARで取得した情報を元に地図を構築する
3. 地図を使って自己位置を補正する
4. ゴールまでの経路を引く
5. 経路に沿って走る

1〜5を繰り返すことで、途中で障害物を見つけても、ぶつかることなくゴールまで走れます。

実際に生成した地図がこちらです。
黒が壁などの障害物、白が通れる床です。
赤い線はエンコーダの値だけで推定した軌跡、青い線はSLAMで補正した軌跡で、緑がスタート、橙がゴールです。

![SLAMで生成した地図](/images/esp32-rover-espinel/slam-map.png)

エンコーダだけで推定した軌跡（赤）は、走るうちに少しずつずれていきます。
SLAMで補正した軌跡（青）は、地図と照らし合わせて自己位置を直しているので、このずれを抑えられています。

#### マルチタスクに対応する

SLAM走行をESP32-S3上で動かすには、車輪の制御とSLAMの処理を並列に実行する必要があります。
mrubyやPicoRubyでは、`mruby-task` というmrbgemが、VMの上でコンテキストを切り替える仕組みを提供しています。

一方、espinelは今のところESP32でしか動きません。
ESP32であればFreeRTOSが必ずあるので、それを前提にしてよいと判断しました。
そこで、`Task` クラスからFreeRTOSのタスクを生成して、並列処理を実現しています。

https://github.com/yuuu/espinel/pull/39

#### 工夫した点: シミュレータで動作確認

SLAM走行を実装するにあたり、毎回実機に書き込んで動作を確認するのは効率が悪いです。
Claude Codeに頼りながら実装を進めるうえでも、実機への書き込みがボトルネックになってしまいます。

そこで、PC上で動くシミュレータを用意しました。

https://github.com/yuuu/esp32-rover/tree/main/host/slam

シミュレータは、壁で囲まれた部屋の中で仮想のローバーを走らせ、実機と同じ形式のオドメトリとLiDARのバイト列を出力します。
オドメトリには実機と同じように誤差（タイヤごとのずれやノイズ）を乗せているので、SLAMによる補正の効果も確かめられます。

```sh
bin/rover simulate --goal 2.3,1.5   # ゴールとの間を往復させ、地図をout/map.pngに出力
```

#### 実機上で動かす

シミュレータと実機のもっとも大きな違いはCPUの処理性能です。
シミュレータでは問題なく動作していても、ESP32-S3上だと処理が間に合わないという問題が発生しました。

対策として、まずはESP32-S3上でSLAMの処理時間を計測するベンチマークを作り、どこが遅いのかを調べました。

https://github.com/yuuu/esp32-rover/tree/main/firmware/ruby/slam-bench

その結果をもとに、主に次の3つの手を打っています。

**1. 浮動小数点数（Float）を極力使わず、整数（Integer）で計算する**

ESP32-S3のFPUは単精度のみで、RubyのFloat（倍精度）はソフトウェアで計算されます。
Floatの積和が約620nsかかるのに対し、Integerの演算は数ns程度です。
そこで、点ごとに行う計算はすべてIntegerに置き換えました。

**2. インラインRBSで型を明示する**

Spinelは型を推論できないと、値を汎用的な形で扱うため遅くなります。
`#:` コメントで型を書いておくと、Spinelが型を把握して効率のよいコードを生成してくれます。

**3. データ構造を単純にする**

スキャンの点群を「座標の組の配列」ではなく「x座標の配列」と「y座標の配列」に分けたり、地図をバイト列で持ったりして、Spinelが扱いやすい形にしました。

```ruby
class Scan
  attr_reader :xs, :ys #: Array[Integer]
  attr_reader :guess #: Pose

  #: (Array[Integer], Array[Integer], Pose) -> void
  def initialize(xs, ys, guess)
```

@[card](https://github.com/yuuu/esp32-rover/blob/ba70a388404c83129fba7f128500bf7b1b5b3893/firmware/ruby/slam-standalone/slam/int_slam.rb)

1回のスキャン照合にかかる時間は、次のように縮みました。

| 実装 | 照合時間 |
| --- | ---: |
| PC向けの実装そのまま（Float） | 2650ms |
| Integerに置き換え（型注釈なし） | 345ms |
| インラインRBSで型を明示 | 139ms |
| データ構造を単純化 | **58ms** |

LiDARは約120msで1回転します。照合と地図の更新を合わせても、1回転ぶんの処理が次の回転までに終わるようになりました。
さらに、SLAMの処理はもう片方のコアのタスクで動かしているため、10ms周期の車輪の制御も遅れずに回せています。

## 今後の課題

当初の目標であったSLAM走行は実現できました。
現時点で次のような点が課題と感じています。

- 電源スイッチがない
    - シンプルに設計上の不備なのですが、このローバーには電源スイッチがありません
    - 遊び終わったら毎回電池を外す必要があるのでかなり面倒に感じています
- 基板が大きい
    - 初めて作った基板なので勝手がわからなかったというのもありますが、かなりゆとりがあると感じています
    - 頑張れば半分くらいのサイズにはできそうです
- GCの影響を計測できていない
    - Spinelにおいても内部で定期的にGCが動作しています
    - 現状、ロボットが走行している最中にGCが動いたと感じる場面はないですが、リアルタイム性という観点では影響度合いをきちんと計測しておきたいところです

## まとめ

AIが十分に賢くなれば、エンジニアがコードを読んで理解する必要はなくなる、という意見もあります。
それでも、仕組みが気になってしまうのがエンジニアです。
今回はClaude Codeに頼りながらファームウェアを実装しましたが、ソースコードがRubyなので読みやすく、そもそもコード量が少ないのはやはりメリットだと感じました。

紙面の都合上、説明を割愛した部分も多々ありますが、Spinelを使ってSLAMローバーを制御するまでの流れは以上のとおりです。
みなさんが、Rubyを使ってロボットを開発する際の参考になれば幸いです。
