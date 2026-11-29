### @explicitHints true
# 課題1：重い荷物を運ぼう

```python
for i in range(2):
pass
agent.collect_all()
agent.move(FORWARD, 5)
agent.place(FORWARD)
```

## 手順1

**パート1：** エージェントが荷物を拾い、**前へ6ブロック** 進んでから、**前に** 荷物を置くコードを書きましょう。

## 手順2

**パート2：** 荷物を置いたら、スタート地点に戻るようにしましょう。全体を `for` で囲み、同じ動きを **4回** くり返します。運んだ荷物は、自動で積み上がります。

### ~ tutorialhint

くり返す処理は、`for` の次の行から **Tab** キーで右にずらします。この字下げを「インデント」といいます。


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
