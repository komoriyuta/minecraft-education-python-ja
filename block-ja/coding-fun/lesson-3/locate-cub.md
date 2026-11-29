### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 子グマを探そう！

## ステップ1
道の長さがわからなくても掘り進めるように、``||loops:条件が成り立つ間くりかえす||`` と ``||agent:エージェントがブロックを見つける||`` を使おう。自分が通れるように **前と上の雪をこわして** ね。できたら **実行（▶）** を押し、Minecraftで動かそう。

#### ~ tutorialhint
ブロックをつなぐときは形をよく見てね。``||agent:エージェントを前に移動||`` も使おう。

```template
player.onChat("cub", function () {
    while (agent.detect(AgentDetection.Block, FORWARD)) {
    	
    }
})
```

```ghost
player.onChat("cub", function () {
    while (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
        agent.destroy(UP)
    }
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
