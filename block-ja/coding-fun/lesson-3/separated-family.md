### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# はぐれた家族を助けよう！

## ステップ1
氷のわれ目に橋をかけよう。エージェントに **オークの板材を64個** 渡しておいてね。

#### ~ tutorialhint
「条件が成り立つ間くりかえす」の条件に **ではない** を使うことを忘れずに。どこにブロックを置くとよいかな？


```ghost
player.onChat("family", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
        agent.place(DOWN)
        agent.move(FORWARD, 1)
        agent.turn(LEFT_TURN)
    }
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
