### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# まわりを調べて進もう

## ステップ1
**下のブロックが石の間**、進む処理をくりかえそう。前にブロックが **なければ前へ進み**、あれば **左を向く** ようにしてね。


```template
player.onChat("inspect", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) == STONE) {

    }
})
```

```ghost
player.onChat("inspect", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) == STONE) {
        if (!(agent.detect(AgentDetection.Block, FORWARD))) {
            agent.move(FORWARD, 1)
        } else {
            agent.turn(LEFT_TURN)
        }
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
