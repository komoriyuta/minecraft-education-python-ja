### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 鉱山

## 金を掘ろう！ @showdialog

島の技術を発展させるために使える、金鉱石が見つかったよ。人が入るには危ない場所なので、マイケルがエージェントで掘ってほしいと言っています。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/mine/cover.png)

## ステップ1

マイケルは、地中のどのあたりに金があるか知っているよ。掘る場所の目印に、地面を丸石にしてくれました。

まず ``||agent:agent.move||`` で、最初の目印へ動かそう。

**前（FORWARD）に1ブロック進み、丸石の上に乗せよう。**

```python
agent.move(FORWARD, 1)
```

## ステップ2

金は地面から3ブロック下にあるそうだよ。掘ってみよう！

``||agent:agent.destroy||`` と ``||agent:agent.move||`` で `DOWN`（下）へ掘り進みます。``||loops:for||`` で3回くりかえそう。

**下のブロックをこわして下へ移動する処理を、``||loops:for||`` で3回くりかえそう。**

```python
for dig in range(0,3):
    agent.destroy(DOWN)
    agent.move(DOWN, 1)
```

## ステップ3

3ブロック下まで来たら、``||agent:agent.inspect||`` でさらに下を調べ、``||logic:if||`` で金か確認しよう。金以外をこわすと、**エージェントが島から落ちるかもしれない** ので気をつけてね。

**下のブロックが `GOLD_ORE` ならこわす、``||logic:if||`` を加えよう。**

```python
for dig in range(0,3):
    agent.destroy(DOWN)
    agent.move(DOWN, 1)
block = agent.inspect(AgentInspection.BLOCK, DOWN)
if block == GOLD_ORE:
    agent.destroy(DOWN)
```

## ステップ4

金だけを掘り、石は残せたね。エージェントを地上へ戻そう！

**``||agent:agent.move||`` で、上へ `3ブロック` 動かそう。**
```python
for dig in range(0,3):
    agent.destroy(DOWN)
    agent.move(DOWN, 1)
block = agent.inspect(AgentInspection.BLOCK, DOWN)
if block == GOLD_ORE:
    agent.destroy(DOWN)
agent.move(UP, 3)
```

## ステップ5

できたコードで、最初の穴を掘ってみよう。

## ステップ5

基本の処理ができたね。全体をまとめて動かしてみよう！

ほとんどできているけれど、もうひと工夫しよう。

**外側にもう1つ ``||loops:for||`` を作り、穴を調べる処理を `3回` くりかえそう。毎回、最後に前へ進むようにしてね。**

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
