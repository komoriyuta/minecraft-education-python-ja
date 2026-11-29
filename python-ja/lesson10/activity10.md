### @explicitHints true
### @hideIteration true

# 課題10：リストで調べよう

```python
agent.move(FORWARD, 5)
pos(0, 0, 0)
player.say("できました")
agent.place(LEFT)
agent.inspect(AgentInspection.BLOCK, DOWN)
agent.turn(RIGHT_TURN)
agent.destroy(BACK)
agent.drop_all(FORWARD)
agent.collect_all()
loops.pause(500)
for i in range(10):
    pass
if True:
    pass
else:
    pass
elif:
    pass
while True:
    pass
```

## 手順1

各行の先頭と末尾にある引用符（**'**）を消しましょう。まず、`sort()` でリストをABC順に並べ、**2番目**のブロックを調べます。その種類のブロックに立ち、ボタンを押してエージェントを移動させます。次に、`reverse()` でリストを逆順にし、`pop()` で **4番目**を取りのぞきます。残ったリストの **6番目**のブロックを調べ、あなたがそのブロックに立ちましょう。リストの番号は0からなので、2番目は `[1]`、4番目は `[3]`、6番目は `[5]` です。

```template
'block_list = ["DIAMOND", "ICE", "EMERALD", "STONE", "WOOD", "GOLD", "QUARTZ"]'
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
