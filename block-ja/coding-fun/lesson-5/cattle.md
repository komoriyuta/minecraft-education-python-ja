### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 牛を守ろう

## ステップ1
はじめのコードを動かしてみよう。このコードでは、ブロック数を数えなくてもエージェントを動かせます。道をよく見て、曲がる命令を加えよう。最後に **金の感圧板** に着くようにしてね。

```template
player.onChat("sheep", function () {
    while (!(agent.detect(AgentDetection.Block, FORWARD))) {
        agent.move(FORWARD, 1)
    }
    agent.turn(LEFT_TURN)
})

``` 


```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
