### @explicitHints true

# 課題2：石を取りのぞこう

```python
agent.destroy(FORWARD)
agent.place(RIGHT)
agent.collect_all()
agent.move(FORWARD, 5)
agent.till(BACK)
for i in range(4):
      pass
if agent.inspect(AgentInspection.BLOCK, FORWARD) == GRASS:
    pass
else:
    pass
```

## 手順1

**パート1：** 道をふさいでいる **石** をこわして拾いながら、エージェントを前へ進ませましょう。

### ~ tutorialhint

ブロックの種類を調べて比べるには、次の形を使います。`DIRECTION` を方向、`BLOCK_TYPE` を調べたいブロックの定数名に置きかえましょう。

```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

## 手順2

**パート2：** **草ブロック** があったら、耕して苗木を植える処理を足しましょう。

### ~ tutorialhint

ブロックの種類を調べて比べるには、次の形を使います。`DIRECTION` を方向、`BLOCK_TYPE` を調べたいブロックの定数名に置きかえましょう。

```python
agent.inspect(AgentInspection.BLOCK, DIRECTION) == BLOCK_TYPE
```

```template
// ここから下に、自分の関数を書こう
// 下の関数で何をするか、コメントを書こう｜パート 1
// 関数1を定義しよう｜パート 1
// エージェントの前のブロックをこわそう｜パート 1
    agent.move(FORWARD, 1)
// 下の関数で何をするか、コメントを書こう｜パート 2
// 関数2を定義しよう｜パート 2
// エージェントを前へ動かそう｜パート 2
// エージェントの後ろを耕そう｜パート 2
// エージェントの後ろに置こう｜パート 2
// ここから下の案内を、自分のコードに置きかえよう
// くり返しを書こう（12回）｜パート 1
// inspectでSTONEか調べ、ifとelseで動きを分けよう｜パート 1
// 石を取りのぞく関数を呼び出そう｜パート 1
// elifで、調べたブロックがGRASSか確かめよう｜パート 2
// 木を植える関数を呼び出そう｜パート 2
// 条件に当てはまらなかったときのelseを書こう｜パート 1
// エージェントを前へ動かそう｜パート 1
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
