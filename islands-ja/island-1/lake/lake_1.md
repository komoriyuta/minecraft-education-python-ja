### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# Pythonの島1 ― 湖

```template
agent
```

## エージェントを動かしてみよう @showdialog

この課題では、エージェントの動かし方を覚えよう！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/lake/lake.jpg)

## Pythonのプログラムをおさらい

Pythonのプログラムは、1つ以上の命令でできています。コンピューターは上から順に実行するよ。

## きみのエージェント

ワールドを見回してみよう。青いダイヤモンドのブロックにエージェントが立っているよ。

この小さなロボットは、あちこちに移動できて、空も飛べるんだ！

次のステップで、エージェントに移動の命令を出してみよう。

## エージェントを動かそう

`||agent:agent.move(DIRECTION, DISTANCE)||` でエージェントを動かそう。

**`DIRECTION` を `FORWARD`（前）にしてみよう。`BACK`（後ろ）や `LEFT`（左）にするとどうなるかな？**
**`DISTANCE`（距離）を2や3にすると、どうなるかな？**

```python
agent.move(FORWARD, 1)
```

## 目標1 @showdialog

上下左右、前後に動かせるようになったね。少しむずかしい課題にも挑戦しよう！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/lake/target_1.jpg)

## 目標1まで進もう
`||agent:agent.move(DIRECTION, DISTANCE)||` で、金のブロックの上の感圧板までエージェントを動かせるかな？

**`||agent:agent.move(DIRECTION, DISTANCE)||` を使って、金のブロックまで進ませよう。**

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
