### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# オオカミを近づけないようにしよう

## ステップ1
**トリップワイヤー** を置いて、オオカミが入らないようにしよう。``||agent:エージェントにブロックを渡す||`` でトリップワイヤーを **64個** 用意してね。``||loops:条件が成り立つ間くりかえす||`` に条件を入れよう。

#### ~ tutorialhint
条件に **ではない** を使ってね。

```blocks
player.onChat("hazing", function () {
    agent.setItem(TRIPWIRE, 64, 1)
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
    	
    }
})

``` 
```ghost
player.onChat("hazing", function () {
    agent.setItem(TRIPWIRE, 64, 1)
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
        agent.place(DOWN)
        agent.move(FORWARD, 1)
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
