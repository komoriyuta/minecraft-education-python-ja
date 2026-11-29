### @explicitHints true
### @hideIteration true
# 課題3：障害物をよけよう

```python
agent.detect(AgentDetection.BLOCK, FORWARD)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## 手順1

エージェントが障害物を見つけて、よけながら進むコードを書きましょう。`if`、`elif`、`else` で動きを分けます。`if` の条件では、2つの `agent.detect()` を **and not** でつなぎます。`elif` では **and** でつなぎます。`and not` でつなぐ形は次のとおりです。`DIRECTION` は、調べたい方向に置きかえます。

```python
agent.detect(AgentDetection.BLOCK, DIRECTION) and not agent.detect(AgentDetection.BLOCK, DIRECTION)
```

### ~ tutorialhint

`A and B` は「AもBも成り立つ」、`A and not B` は「Aは成り立ち、Bは成り立たない」という意味です。

```template
// ここから下の案内を、自分のコードに置きかえよう
// くり返しを書こう（23回）
// 2つのdetectをand notでつなぎ、ifとelseで動きを分けよう
agent.move(LEFT, 1)
// 2つのdetectをandでつないだelifの条件を書こう
agent.move(RIGHT, 2)
// 条件に当てはまらなかったときのelseを書こう
agent.move(FORWARD, 1)
// くり返しはここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
