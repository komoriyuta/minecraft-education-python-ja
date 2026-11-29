### @explicitHints true
### @hideIteration true
# 課題6：地中の宝物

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

エージェントの後ろにあるダイヤモンド鉱石を掘り、取れたダイヤモンドを反対側の回収場所へ運んで落としましょう。次に元の場所へ戻り、新しく出てくるエメラルド鉱石も掘って、回収場所へ運びます。


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
