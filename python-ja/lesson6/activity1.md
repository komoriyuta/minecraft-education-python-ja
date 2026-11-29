### @explicitHints true

# 課題1：止まろう、進もう

```python
loops.pause(2000)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
agent.detect(AgentDetection.BLOCK, FORWARD)
```

## 手順1

**パート1：** 左側にブロックが **あるときだけ**、エージェントを進ませましょう。ブロックがあるか調べる条件には、`agent.detect()` を使います。

```python
agent.detect(AgentDetection.BLOCK, LEFT)
```

## 手順2

**パート2：** 今度は、左側にブロックが **ないとき** に進むように変えましょう。条件の前に **not** をつけると、「そうではない」という意味になります。

## 手順3

**パート3：** `loops.pause()` で待ったあと、もう一度エージェントを進ませて、最後の金ブロックにたどり着けるようにしましょう。

### ~ tutorialhint

**1000ミリ秒（ms）＝1秒** です。`loops.pause(2000)` は2秒待つ命令です。

```template
// ここから下の案内を、自分のコードに置きかえよう
// くり返しを書こう（7回）｜パート 1
// 下の条件の前にnotを足そう｜パート 2
// detectで調べるifの条件を書こう｜パート 1
// エージェントを前へ動かそう｜パート 1
// detectで調べるifの条件を書こう｜パート 3
loops.pause(2000)
// エージェントを前へ動かそう｜パート 3
// くり返しはここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
