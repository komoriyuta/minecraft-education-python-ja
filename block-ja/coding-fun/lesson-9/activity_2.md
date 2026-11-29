### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 深いところの石

## ステップ1
用意されたコードを直そう。**左に金ブロックが見つかるまで**、下へ掘り進むのが目標です。途中で前に **石** を見つけたら、集めてね。

```template
player.onChat("dig", function () {
    while (agent.inspect(AgentInspection.Block, LEFT) == AIR) {
        agent.destroy(DOWN)
        agent.move(DOWN, 1)
            if (agent.inspect(AgentInspection.Block, FORWARD) != GRASS) {
                player.say("石を見つけた！")
                agent.destroy(FORWARD)
                agent.collectAll()
        }
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
