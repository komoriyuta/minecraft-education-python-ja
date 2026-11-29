### @explicitHints true

# 課題1：水を止める壁

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD)
while True:
      pass
```

## 手順1

**パート1：** 前にレッドストーンダストがある間、エージェントが前へ進むコードを書きましょう。

## 手順2

**パート2：** 進みながら、エージェントの右側に **高さ2ブロック** の壁を作る処理を足しましょう。

### ~ tutorialhint

必要なブロックは、エージェントの持ち物に入っています。そのまま使えます。

```template
// ここから下の案内を、自分のコードに置きかえよう
// detectを条件にしたwhileのくり返しを書こう｜パート 1
// エージェントの右にブロックを置こう｜パート 2
// エージェントを上へ動かそう｜パート 2
// エージェントの右にブロックを置こう｜パート 2
// エージェントを元の高さまで下げよう｜パート 2
    agent.move(FORWARD, 1)
// whileのくり返しはここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
