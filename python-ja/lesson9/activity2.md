### @explicitHints true
### @hideIteration true
# 課題2：明かりをつけよう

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

エージェントを通路に沿って進ませながら、レッドストーンブロックの上にレッドストーンランプを置きましょう。

### ~ tutorialhint

必要なブロックは、エージェントの持ち物に入っています。


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
