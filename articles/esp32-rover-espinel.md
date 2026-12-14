---
title: "ESP32とRubyで動くSLAMローバー「esp32-rover」を作った"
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
それはRubyで書かれたプログラムをC言語に変換するAOTコンパイラとのこと。

これを使えばロボット制御もRubyで行えるはず。ということで今回、SLAMローバーを開発しました。

## esp32-rover

### 作ったもの

動画のように障害物を回避しながら、予め設定したゴールに向かって自動運転するローバーを作りました。

https://github.com/yuuu/esp32-rover

このリポジトリにはハードウェアおよびソフトウェア(ファームウェア)の両方が含まれています。
フレームはCADデータとして公開しており、お手元の3Dプリンタで印刷が可能です。
基板はKiCadのプロジェクトで、[JLCPCB](https://jlcpcb.com/jp) 等へ発注することで、製造できます。

もちろん、ファームウェアもお手元のPCでビルド・書き込みできます。

### 現在のステータス

動画のようなSLAM(Simultaneous Localization and Mapping)走行を実現しています。

このローバーは上部に搭載された青い部品(LiDAR)で周囲の障害物を検知し、地図情報を構成しています。
また、モーターに取り付けられたエンコーダにより回転数を取得し、自分の向いている方向や進んだ距離を推定しています。

これらの情報を使いながら、障害物にぶつからないようにゴールを目指して走行します。

## ハードウェア

### 部品構成

主な部品は以下のとおりです。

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

### 3Dプリントのフレーム（Rubyによるパラメトリック設計）

![Rubyで生成したフレームのモデル（青が3Dプリント部品）](/images/esp32-rover-espinel/frame.png)

フレームはすべて3Dプリントです。直径130mmの円形デッキを3段に重ね、全高は約141mmです。

| 段 | 載せているもの |
| --- | --- |
| ベース | モーター、電池ボックス、キャスター |
| ミッドデッキ | メイン基板 |
| トップデッキ | LiDAR |

フレームのモデルはRubyのスクリプト（`cad/frame.rb`）で生成しています。
印刷用のSTLはこのRubyスクリプトから生成します。
この部分は自作のRubyGemである [freecad-rb](https://github.com/yuuu/freecad-rb) を使っています。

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

そのため、部品を変えて寸法が1つ変わっても、関係する部分が連動して変わります。
Rubyのソースコードで管理されていることで、Claude Codeを使って編集できますし、変更の差分をgitで追いやすいです。

部品の形は、箱や円柱を足し引きして組み立てます。生成した部品は `.FCStd` にまとめて保存し、印刷向きに置き直してSTLに書き出します。

```ruby
doc = FreeCAD::Document.new("RoverFrame")
grp_p = doc.add_group("Printed")
printed_assy.each { |name, shp| doc.add_shape(name, shp, group: grp_p) }
doc.save(File.join(OUT_DIR, "frame.FCStd"))

# STL (print orientation: flat face down)
printed.each { |name, shp| shp.on_floor.export_stl(File.join(stl_dir, "#{name}.stl"), tolerance: 0.05, angle: ANGLE) }
```

#### 印刷する部品

`cad/stl/` には次のSTLが出力されます。どれも、平らな面を下にした印刷向きで出力しています。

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

#### テストピースで実物に合わせる

印刷物のはめあいは実際に印刷してみないと分かりません。
全体を何度も印刷しなおすのは大変なので `cad/test_fit.rb` で、フレームの形状から必要な部分だけを切り出した小さなテストピースを作れるようにしています。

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

### メイン基板（KiCad）

![KiCadで設計したメイン基板（3Dビューア）](/images/esp32-rover-espinel/pcb.png)

マイコン、モータードライバ、電源をまとめたメイン基板を KiCad で設計しました。
60×60mmの2層基板で、部品はすべてスルーホールです。四隅のM3穴は50mmピッチで、ミッドデッキに固定します。

基板を自作したのは今回が初めてです。
入門にあたりこちらの本を参考にさせていただきました。

https://kosakalab.booth.pm/items/8151716

また、KiCadもMCP連携が可能であり、こちらのプラグインを活用しています。
https://github.com/Orchis-ai-LLC/Konnect-EDA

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

LiDAR(YDLIDAR X2)は送信専用なので、XIAOからはTXだけを受けています。
M_CTRはXIAOに接続しているものの入力のままとしており、既定の回転速度で使っています。

## ファームウェアのプラットフォーム - espinel

[espinel](https://github.com/yuuu/espinel) とは [Spinel](https://github.com/matz/spinel) を使ってRubyでESP32のファームウェアを開発するため、私が開発したプラットフォームです。

https://github.com/yuuu/espinel

ちなみに、読み方は「いーえすぴねる」です。

### espinelでできること

espinelはRubyGemとして提供しています。
次のようにRubyGemをインストールし、プロジェクトを作成します。

```sh
$ gem install espinel
$ espinel new hello --example hello
$ cd hello
```

そして、次のようにESP32-S3向けにビルドして、実機上でHello,worldプログラムを動作させられます。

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

動いているソースコードは次のような内容で、まさしくRubyです。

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

私はPicoRubyにもコントリビュートしていますし、　[R2P2-ESP32](https://github.com/picoruby/R2P2-ESP32) というプラットフォームの開発もしているので、 それらとの違いについても言及しておきます。
[espinel](https://github.com/yuuu/espinel) はPicoRubyを置き換えるものではありません。具体的には次のような点で異なります。

- マイコン上でRubyプログラムをコンパイルする仕組みがありません。従ってPicoRubyのようにマイコン上で　`irb` を実行するといったことはできません。
- 現時点では複数のマイコンをカバーするプラットフォームではありません。今後の構想としてアイデアはありますが、まだ実装に至っていません。
- mrubyやPicoRubyのエコシステムであるmrbgemを利用することもできません。
- 上記のような利便性や柔軟性と引き換えに、省メモリ性や高速処理性を提供します。

## SLAMローバーの開発

ここまでがSLAMローバーのいわばベースであり、これらの上にSLAMローバーとして動作させるためのプログラミングをしていきました。

### 自己位置推定

まずはモーターのエンコーダ値を読み取ることで、ローバーが自分の向いている方向や進んだ距離を把握できる状態にします。
エンコーダの読み取りは、ESP32-S3に搭載されている [Pulse Counter](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/pcnt.html) というモジュールを活用しています。

このモジュールをRubyのクラスとして使えるよう、spinパッケージを作成しました。

https://github.com/yuuu/espinel/tree/main/packages/pulse_counter

`PluseCounter` クラスによりモーターの回転数が取得でき、これを活用して方向や進んだ距離を計算しています。
このあたりのソースコードがその処理をしています。

https://github.com/yuuu/esp32-rover/blob/ba70a388404c83129fba7f128500bf7b1b5b3893/firmware/ruby/packages/rover/drive.rb#L57-L64

一昔前は自己位置推定を正確に行うためのチューニングはそれなりに大変でした。
今ではCADデータを読み込ませつつ、Claude Codeに実装させることができ、非常に楽でした。

### LiDARによる周囲の検知

自己位置の推定ができたら、次は周囲の状況を検知できるようにします。
周囲の検知にはLiDARを使用します。
LiDARはUARTで接続されているため、まずはUARTのspinパッケージを作成しました。

https://github.com/yuuu/espinel/tree/main/packages/uart

`UART` クラスによりUART通信できるようになったので、これをラップする形で　`Lidar` クラスを実装しています。

https://github.com/yuuu/esp32-rover/blob/main/firmware/ruby/packages/rover/lidar.rb

この `Lidar` クラスで受信したバイト列をそのまま `X2Parser` クラスに渡して解析しています。

https://github.com/yuuu/esp32-rover/blob/main/firmware/ruby/slam-standalone/slam/x2_parser.rb

### SLAM走行

#### SLAMの概要

SLAM走行で行っていることはざっくり次の通りです。

1. 自己位置推定する
2. LiDARで取得した情報を元に地図を構築する
3. 地図を使って自己位置を補正する
4. ゴールまでの経路を引く
5. 経路に沿って走る

1〜5を繰り返すことで、障害物を見つけた際にもぶつかることなくゴールまで走行ができます。

#### シミュレータで動作確認

SLAM走行を実装するにあたり、毎回実機に書き込んで動作を確認するのは効率が悪いです。
Claude Codeに頼りながら実装を進めていくという点でも、実機への書き込みがボトルネックになってしまいます。

そこで、PC上で動くシミュレータを用意しました。

https://github.com/yuuu/esp32-rover/tree/main/host/slam

シミュレータは、壁で囲まれた部屋の中で仮想のローバーを走らせ、実機と同じ形式のオドメトリとLiDARのバイト列を出力します。
オドメトリには実機と同じように誤差（タイヤごとのずれやノイズ）を乗せているので、SLAMによる補正の効果も確かめられます。

```sh
bin/rover simulate --goal 2.3,1.5   # ゴールとの間を往復させ、地図をout/map.pngに出力
```

ポイントは、SLAMの処理もファームウェアの処理も、すべてRubyで書いていることです。
espinelで書いたファームウェアのうち、ハードウェアに触れない部分（SLAMや走行モードの制御）は、そのままCRubyで動かしてシミュレータにつなげられます。

https://github.com/yuuu/esp32-rover/blob/main/firmware/ruby/slam-standalone/sim/run.rb

シミュレータは実時間より速く進むので、実機に書き込まずに何度でも試せます。
Claude Codeにも、シミュレータで試しては直すサイクルを回してもらいました。

#### マルチタスクに対応する

SLAM走行をESP32-S3上で動作させる際、並列処理をどのように実現するかを考える必要がありました。
mrubyやPicoRubyだと `mruby-task` と呼ばれるmrbgemがVMの上でコンテキストを切り替える仕組みを提供しています。

espinelは現状ESP32上での動作を前提としています。
これはつまり、FreeRTOSが存在していることを前提にしてよいだろうと判断し、`Task` クラスを経由してFreeRTOS上のタスクを生成することで並列処理を実現しています。
https://github.com/yuuu/espinel/pull/39

#### 実機上で動かす


## 今後の課題

## まとめ
