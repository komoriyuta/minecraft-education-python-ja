### @explicitHints true

# 課題3：猫の名前を調べよう

```python
player.say("hi")
```

## 手順1

猫の名前のリストで、最後の名前を **"Shadow"** に変えましょう。`player.say()` で、リストの **最後** の名前を表示します。次に **「猫を選ぶ」** ボタンを押し、チャットに出た名前の猫を選びます。

### ~ tutorialhint

リストの値は、`リスト名[番号] = "新しい名前"` の形で変えられます。説明用の「リスト名」と「番号」を、実際の名前と数に置きかえてね。

## 手順2

`sort()` を使って、猫の名前をABC順に並べましょう。`player.say()` で **4番目** の名前を表示します。番号は0からなので、4番目は `Cat_Names[3]` です。**「猫を選ぶ」** を押し、チャットに出た名前の猫を選びましょう。

### ~ tutorialhint

リストの番号は **0** から始まります。最初の項目は `[0]` です。

## 手順3

`reverse()` を使って、猫の名前を逆の順番にしましょう。`player.say()` の番号は、そのままにします。**「猫を選ぶ」** を押し、チャットに出た名前の猫を選びましょう。

```template
Cat_Names= ["Smokey", "Oreo", "Sammy", "Patch", "Princess", "Snowy"]
// ここから下の案内を、自分のコードに置きかえよう
// 最後の名前をShadowに変えよう｜手順 1
// リストの名前をABC順に並べよう｜手順 2
// 名前を逆の順番に並べよう｜手順 3
// 下のリストの番号を変えよう｜手順 1,2,3
player.say(Cat_Names[0])
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
