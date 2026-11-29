### @explicitHints true
# 課題3：そうじをしよう

```python
for i in range(2):
pass
agent.collect_all()
agent.move(FORWARD, 5)
agent.drop_all(FORWARD)
```

## 手順1

**パート1：** エージェントが小さなカーペットのすべてのマスを通り、ごみを拾うコードを書きましょう。

### ~ tutorialhint

内側と外側のくり返しには、別々の変数名を使いましょう。

## 手順2

**パート2：** 大きなカーペットもそうじしましょう。パート1の動きを、`for` で **3回** くり返します。最後に、集めたごみをエージェントの **右側** にあるごみ箱へ落としましょう。

### ~ tutorialhint

くり返しの中に、さらにくり返しを入れるときは、内側の処理をもう1段字下げします。

```template
// ここから下の案内を、自分のコードに置きかえよう
// くり返し3を書こう｜パート 2
// くり返し1を書こう｜パート 1
agent.collect_all()
agent.move(FORWARD, 1)
// くり返し1はここまで
agent.move(RIGHT, 1)
// くり返し2を書こう｜パート 1
// エージェントのまわりのアイテムをすべて拾おう｜パート 1
// エージェントを後ろへ動かそう｜パート 1
// くり返し2はここまで
// エージェントを右へ動かそう｜パート 2
// くり返し3はここまで
// 持ち物をすべて右へ落とそう｜パート 2
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
