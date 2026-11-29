### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# まわりを調べて進もう

## ステップ1
**下にブロックがある間**、前へ進もう。下を調べて **空気** だったら、``||player:チャットに表示する||`` で **「クレーターを見つけた！」** と知らせてね。



```template
player.onChat("crater", function () {
            player.say("クレーターを見つけた！")
})
```
```ghost
player.onChat("1", function () {
    while (agent.detect(AgentDetection.Block, DOWN)) {
        agent.move(FORWARD, 1)
    }
    if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
        player.say("クレーターを見つけた！")
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
