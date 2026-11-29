### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 石を探そう

## ステップ1
用意されたコードを直そう。**左へ4ブロック動き、下をこわして、下へ1ブロック進む** ようにしてね。前が **石** なら「石を見つけた！」と表示して、**前をこわし、全部集めます**。石でなければ「ここには石がないよ」と表示しよう。毎回、最後に **上へ1ブロック動いて** 地表へ戻ります。これを **4回** くりかえしてね。





```template
player.onChat("stone", function () {
    for (let index = 0; index < 3; index++) {
        agent.move(RIGHT, 4)
        agent.destroy(DOWN)
        agent.move(DOWN, 1)
        if (agent.inspect(AgentInspection.Block, FORWARD) != STONE) {
            player.say("石を見つけた！")
            agent.destroy(FORWARD)
            agent.collectAll()
        } else {
            player.say("ここには石がないよ")
        }
        agent.move(UP, 1)
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
