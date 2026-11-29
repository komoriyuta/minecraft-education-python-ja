### @explicitHints true

# 課題2：左かな？ 右かな？

```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
for i in range(2):
      pass
if True:
      pass
```

## 手順1

**パート1：** `if` と `else` で、条件によって動きを変えましょう。標識に着いたら左を向き、それ以外は前へ進んで、金ブロックを目指します。`agent.inspect()` で前のブロックの種類を調べ、変数 **left** と比べましょう。

```python
agent.inspect(AgentInspection.BLOCK, FORWARD)
```

用意されている `left = BLUE_GLAZED_TERRACOTTA`（左の標識）と `right = PINK_GLAZED_TERRACOTTA`（右の標識）を使います。

### ~ tutorialhint

2つの値が同じか調べるときは、**==** を使います。

## 手順2

**パート2：** 左にも右にも曲がりながら、金ブロックまで進めるようにしましょう。`if` と `else` の間に **elif** を足して、もう一つの条件を調べます。

### ~ tutorialhint

`elif` の条件では、`agent.inspect()` で調べたブロックを、変数 **right** と比べましょう。

```template
left = BLUE_GLAZED_TERRACOTTA
right = PINK_GLAZED_TERRACOTTA
// ここから下の案内を、自分のコードに置きかえよう
// 下のくり返しの回数を9から21に変えよう｜パート 2
// くり返しを書こう（9回）｜パート 1
// inspectで種類を調べ、ifとelseで動きを分けよう｜パート 1
agent.turn(LEFT_TURN)
// inspectで調べるelifの条件を書こう｜パート 2
// エージェントを右に向けよう｜パート 2
// 条件に当てはまらなかったときのelseを書こう｜パート 1
// エージェントを前へ動かそう｜パート 1
// くり返しはここまで｜パート 1
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
