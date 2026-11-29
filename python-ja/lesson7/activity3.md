### @explicitHints true

# 課題3：家の土台を作ろう

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD)
while True:
      pass
```

## 手順1

**パート1：** レッドストーンダストの線に沿って進み、左側にブロックを置いて、小さな家の土台を作りましょう。**2つの `while`** を使います。まっすぐ進む部分と、外側の角を曲がる部分を分けて考えましょう。

## 手順2

**パート2：** 大きな家の土台も作れるようにしましょう。内側の角を曲がるための動きと、もう一つの `while` を追加します。

### ~ tutorialhint

内側の角では、線より1ブロック先へ進んでブロックを置き、元の位置へ戻る動きが必要です。

```template
// ここから下の案内を、自分のコードに置きかえよう
// detectを条件にしたwhileのくり返し1を書こう｜パート 1
// エージェントの左にブロックを置こう｜パート 1
// エージェントを前へ動かそう｜パート 1
// detectを条件にしたwhileのくり返し2を書こう｜パート 1
agent.turn(LEFT_TURN)
// エージェントを前へ動かそう｜パート 1
// whileのくり返し2はここまで
// detectを条件にしたwhileのくり返し3を書こう｜パート 2
// エージェントの左にブロックを置こう｜パート 2
// エージェントを前へ動かそう｜パート 2
// エージェントの左にブロックを置こう｜パート 2
// エージェントを後ろへ動かそう｜パート 2
// エージェントを右に向けよう｜パート 2
// whileのくり返し3はここまで
// whileのくり返し1はここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
