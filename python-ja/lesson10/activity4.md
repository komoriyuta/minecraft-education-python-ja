### @explicitHints true
### @hideIteration true

# 課題4：春の花を植えよう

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
for index in range(10):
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

コード画面には、まだ正しく動かないコードがあります。各行の先頭と末尾にある引用符（**'**）を消しましょう。このコードでは、エージェントが1列ずつ進んで、草ブロックに花を植えます。条件を追加し、くり返しのまちがいを直して、すべての草ブロックに花を植えられるようにしましょう。

```template
'for index in range(4):'
'   for index2 in range(8):'
'        if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:'
'            agent.place(DOWN)'
'        agent.move(FORWARD, 1)'
'   agent.turn(RIGHT_TURN)'
'   agent.move(FORWARD, 1)'
'   agent.turn(RIGHT_TURN)'
'   for index3 in range(8):'
'       if True:'
'           agent.place(DOWN)'
'       agent.move(FORWARD, 1)'
'   agent.turn(LEFT_TURN)'
'   agent.move(FORWARD, 1)'
'   agent.turn(LEFT_TURN)'
```


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
