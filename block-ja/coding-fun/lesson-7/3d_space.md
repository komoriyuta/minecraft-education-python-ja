### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 上と下の金ブロックを集めよう

## ステップ1
エージェントを **金ブロック** まで動かして、集めよう。まず地面の高さで集め、そのあと **3ブロック上へ移動** して、同じように集めてね。

```template
player.onChat("3D", function () {
    for (let index = 0; index < 2; index++) {
    }
})
```
```ghost
player.onChat("3D", function () {
    for (let index = 0; index < 2; index++) {
        while (agent.inspect(AgentInspection.Block, FORWARD) != GOLD_BLOCK) {
            if (!(agent.detect(AgentDetection.Block, FORWARD))) {
                agent.move(FORWARD, 1)
            } else {
                agent.turn(LEFT_TURN)
            }
        }
        agent.destroy(FORWARD)
        agent.collectAll()
        agent.move(UP, 3)
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
