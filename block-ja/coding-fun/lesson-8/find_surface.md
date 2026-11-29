### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# マグマまで進もう

## ステップ1
まずエージェントを **前へ動かそう**。そのあと、**下を調べてマグマではない間**、下へ進むようにしてね。


```ghost
player.onChat("magma", function () {
    agent.move(FORWARD, 1)
    while (agent.inspect(AgentInspection.Block, DOWN) != MAGMA_BLOCK) {
        agent.move(DOWN, 1)
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
