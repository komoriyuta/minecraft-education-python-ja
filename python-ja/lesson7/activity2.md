### @explicitHints true
### @hideIteration true
# 課題2：火が広がらない壁

```python
agent.turn(LEFT_TURN)
agent.place(RIGHT)
agent.move(FORWARD, 5)
agent.detect(AgentDetection.BLOCK, FORWARD)
while True:
      pass
```

## 手順1

前にレッドストーンダストがある間、エージェントを進ませましょう。進みながら、左側に **高さ1ブロック** の壁を作ります。地面が高くなったら、エージェントも上がって、壁をつなげましょう。

```template
// ここから下の案内を、自分のコードに置きかえよう
// detectでレッドストーンを調べるwhileのくり返し1を書こう
// detectでブロックを調べるwhileのくり返し2を書こう
agent.place(LEFT)
// エージェントを上へ動かそう
// エージェントの左にブロックを置こう
// エージェントを前へ動かそう
// whileのくり返し2はここまで
// エージェントの左にブロックを置こう
// エージェントを前へ動かそう
// whileのくり返し1はここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
