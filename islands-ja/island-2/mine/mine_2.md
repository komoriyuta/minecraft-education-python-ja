### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 鉱山 ― 課題2

## 古い坑道を調べよう @showdialog

エージェントで古い坑道を探検して、鉄を探そう。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/mine/mine_2.gif)

## 鉄を探そう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/mine/dark_mine.jpg)

大きなトンネルから、古い坑道がいくつも分かれているよ。まだ掘られていない鉄があるといううわさです。

奥は暗くて見えないね。エージェントを進ませて、鉄があるか調べてみよう。

## エージェントのコードを書こう

5本の坑道のいちばん奥に、鉄鉱石があるか調べよう。あったら掘ってね！

次の命令をそれぞれ使ってみよう。

- ``||agent:agent.move()||``
- ``||agent:agent.destroy()||``
- ``||agent:agent.inspect()||``

この課題では **笛** も使ってね！

## プログラムを書こう
**`IRON_ORE`（鉄鉱石）が見つかったら、それだけをこわすプログラムを書こう。ほかのブロックはこわさないでね！**

書けたら実行ボタンを押そう。5本の坑道を全部調べ、奥に鉄鉱石がある場所を見つけてね。

```python
if agent.inspect(AgentInspection.Block, FORWARD) == IRON_ORE:
    player.say("鉄鉱石を見つけたよ")
```
```ghost
agent.destroy(FORWARD)
if (agent.inspect(AgentInspection.Block, FORWARD) == IRON_BLOCK){
    agent.destroy(FORWARD)
} else {
    player.say("ここには鉄がなかったよ")
}
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
