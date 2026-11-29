### @explicitHints true
### @hideIteration true
# 課題8：ダイヤモンドを数えよう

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

各行の先頭と末尾にある引用符（**'**）を消しましょう。エージェントを金ブロックへ進ませながら、通ったダイヤモンドブロックの数を数えます。金ブロックに着いたら、数えた分のダイヤモンドブロックを、前に1個ずつ置きましょう。置いたブロックはピストンが自動で積み上げます。

```template
'diamond = 0'
'for index in range(11):'
'    agent.move(FORWARD, 1)'
'for index2 in range(diamond):'
'    agent.place(FORWARD)'
'    loops.pause(500)'
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
