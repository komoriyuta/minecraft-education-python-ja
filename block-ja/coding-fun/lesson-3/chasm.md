### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 大きなわれ目をわたろう！

## ステップ1
氷のわれ目に **橋をかける** コードを作ろう。まず ``||agent:エージェントにブロックやアイテムを渡す||`` で、**オークの板材を64個** 用意してね。エージェントが下にブロックを見つけ **ない間**、``||loops:くりかえす||`` ようにしよう。板材を **下** に置いて **前** に進むと、橋になります。


```template
player.onChat("chasm", function () {
    agent.setItem(PLANKS_OAK, 1, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, DOWN))) {
    	
    }
})
```

```ghost
player.onChat("chasm", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
        agent.place(DOWN)
        agent.move(FORWARD, 1)
    }
})

``` 


```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
