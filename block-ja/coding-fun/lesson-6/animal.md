### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# みんなで作ろう

## ステップ1
動物に合ったすみかを作るために、好きなブロックを選ぼう。これまでのレッスンで使ったブロックが、全部使えるよ！


```ghost
player.onChat("run", function () {
    agent.teleportToPlayer()
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
    	
    }
    agent.place(FORWARD)
    agent.destroy(FORWARD)
    agent.setItem(GRASS, 1, 1)
    for (let index = 0; index < 4; index++) {
    	
    }
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
