### @hideDone true

# Pythonの島 ― 日本語の手引き

## コードの読み方 @showdialog
命令は上から順に動きます。`agent.move` などの名前は、そのまま英語で書いてね。方向は `FORWARD`（前）、`BACK`（後ろ）、`LEFT`（左）、`RIGHT`（右）、`UP`（上）、`DOWN`（下）です。

## エージェントを動かす
`agent.move(FORWARD, 1)` は前に1ブロック、`agent.turn(LEFT_TURN)` は左を向く命令です。`agent.destroy(DOWN)` で下をこわし、`agent.place(DOWN)` で下に置きます。

## 条件とくりかえし
`if` は「もし」。条件が正しいときだけ、その中の処理をします。`else` は「それ以外」。`for i in range(3):` は3回くりかえします。`while` は、条件が正しい間くりかえします。中の処理は空白4つで右にずらして書こう。

## 変数・関数・リスト
`count = 0` で変数に値を入れます。`def my_function():` で処理を関数にまとめ、`my_function()` で呼び出せます。`items = []` で空のリストを作り、`items.append(1)` で値を加えます。

## 困ったとき
今の課題の説明とヒントを読み直そう。赤い下線が出たら、大文字と小文字、かっこ、コロン、行のはじめの空白を確かめてね。[命令ごとの日本語ヘルプ](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)も使えます。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
