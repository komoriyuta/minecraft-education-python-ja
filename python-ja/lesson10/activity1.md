### @explicitHints true
### @hideIteration true

# 課題1：足りない記号は？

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

下のコードには、記号が足りません。コード画面で必要な記号を足し、動くようにしましょう。そのあと、足りなかった記号と同じブロックを、ワールド内の決められた場所に置きます。

```python
for i in range 10
    agent move FORWARD 1
player say  できました
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
