### @explicitHints true
### @hideIteration true

# 課題3：ダイヤモンド？ 土？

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

次の4つの式を、コードで計算しましょう。左から順に、答えが **1** ならダイヤモンドブロック、**0** なら土ブロックを置きます。ブロックはチェストにあります。道を作って、エージェントを金ブロックまで進ませましょう。

```python
1. 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
2. 64 / 4 + 64 / 64 - 128 / 8 - 1
3. 19283746 / 19283746 - 1 + 1000 / 100 - 9
4. 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```
```template
// この式を計算しよう： 10000 / 10000 + 64.64 + 64.64 - 72 - 57.28
//
// この式を計算しよう： 64 / 4 + 64 / 64 - 128 / 8 - 1
//
// この式を計算しよう： 19283746 / 19283746 - 1 + 1000 / 100 - 9
//
// この式を計算しよう： 8 - 9 + 7 + 32 * 2 - 64 / 2 - 38
```


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
