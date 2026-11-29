### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @flyoutOnly 1
### @explicitHints 1


# カメの足あとにそってエージェントを動かそう！

## ステップ1
``||agent:エージェントを前に移動||`` を使って、カメの足あとにそってゲートまで進ませよう。できたら **実行（▶）** を押し、Minecraftで動かしてね。

```ghost
player.onChat("tracks", function () {
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
})
for (let index = 0; index < 4; index++) {
    	
 }
``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
