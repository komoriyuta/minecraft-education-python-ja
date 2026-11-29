### @explicitHints true
### @hideIteration true
# 課題9：エージェントの迷路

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

色のついたブロックを、エージェントの「前へ」「左へ」「右へ」の操作ボタンにしましょう。あなたが立った色に合わせて動くコードを書きます。色のブロックに乗って操作し、エージェントを迷路のゴールへ案内しましょう。

### ~ tutorialhint

`while True:` を使うと、同じ処理をずっとくり返せます。


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
