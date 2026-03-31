# 概要
C# で Windows のウィンドウをキャプチャするサンプルコードです。

# 特徴
- Windows.Graphics.Capture API を使用しています
- 対象のウィンドウが重なっている場合でも正しくキャプチャできます

# 前提
- docker

# 実行方法
```
# ビルド
docker compose run builder

# 実行（3秒おきにウィンドウをキャプチャします）
out/WindowCaptureDemo.exe "<ウィンドウタイトル>"

# 出力
./<ウィンドウタイトル>_1_yyyyMMddHHmmss.png
./<ウィンドウタイトル>_2_yyyyMMddHHmmss.png
./<ウィンドウタイトル>_3_yyyyMMddHHmmss.png
```