Welcome to the Uzuki0.2 wiki!

# Uzuki-
# IoT Sensor Shield for Konashi & Arduino
![](http://www.m-pression.com/image/image_gallery?uuid=2c604bd7-a94c-410a-84ec-3b17d5175fa2&groupId=10157&t=1417437915653)

Uzuki - IoT Sensor Shield for Konashi & Arduino は、ユカイ工学株式会社が開発したiPhone/iPadのためのフィジカル・コンピューティングツールキット Konashi(こなし)にI2Cで接続できる、マクニカが開発したIoTセンサーシールドです。Uzukiは、Konashiだけでなく、ArduinoのシールドとしてもI2Cで接続することができます。
Uzukiには、3軸加速度センサ、温湿度センサ、近接照度UV指数センサが搭載されています。これによりシールドを設置した周囲の温度、湿度、照度、赤外線レベル、UV指数等の環境変数や、振動・衝撃の検知や近接センサによる物体検出等の情報を、Konashi経由でiOSデバイスで利用できます。また、Groveコネクタを介して、市販されている各種I2Cセンサを外部接続することもできます。
Konashiは、iOSからハードウェアにアクセスする開発環境を提供し、マイコン側のファームウェア開発をすることなくソフトウェアエンジニア・デザイナ・アーティストが手軽にプロトタイピングを行うツールとして開発されました。
KonashiのシールドとしてIoT Sensor Shield Uzukiを接続すれば、はんだ付けなしに、各種センサデータを取得するアプリケーションで容易に利用することができます。
Konashiの詳細については、ユカイ工学が提供しているWebページ http://konashi.ux-xu.com/documents
をご参照ください。

## Uzuki搭載センサ

Uzukiに搭載されている各センサはI2Cを介してKonashiに接続され、Konashiのコマンドによって制御されます。センサはKonashiから供給される3V電源で動作します。

![](http://www.m-pression.com/image/image_gallery?uuid=f7a4d4d7-2fac-4a56-a5ae-67e1d4c1810c&groupId=10157&t=1410222911007)

## 製品仕様

加速度センサ	　ADXL345（Analog Devices）
温湿度センサ	　Si7013（Silicon Laboratories）
近接照度UV指数センサ	　Si1145（Silicon Laboratories）
外部I2Cデバイス接続用Groveコネクタ	　4pin Groveコネクタ
iOSサンプルアプリケーションイメージ

Uzukiの各センサはiOSのアプリケーションからKonashiのI2Cを通じてコントロールされ、収集されたセンサデータはBluetooth SmartでiOSデバイスに表示することができます。iOSデバイスのプログラミング用にユカイ工学からkonashi APIが提供されています。
http://konashi.ux-xu.com/documents

![](http://www.m-pression.com/image/image_gallery?uuid=7e32359f-0c04-41d3-be08-83547a8033e3&groupId=10157&t=1408587495578)

## Objective-C / java scriptによるアプリケーション開発

![](http://www.m-pression.com/image/image_gallery?uuid=8d26ee98-fdc9-4c27-9552-2163c12a755e&groupId=10157&t=1401928715289)

※ユカイ工学HPより転載

Supported devices (Konashi)

シリーズ名	機種	使用OS
iPhone	iPhone 4S, iPhone 5, iPhone 5S	iOS6.0〜
(iOS6.1 以降推奨)
iPad	iPad mini,
iPad(第4世代 / 2012年11月モデル),
iPad(第3世代 / 2012年3月モデル)	iOS6.0〜
(iOS6.1 以降推奨)
iPod touch	iPod touch(第5世代)
(注) iPod touch(第４世代)には対応していません	iOS6.0〜
(iOS6.1 以降推奨)