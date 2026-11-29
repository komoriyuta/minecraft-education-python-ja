### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @flyoutOnly 1
### @explicitHints 1


# エージェントを上の金の感圧板まで動かそう！

## ステップ1
``||player:チャットコマンドを入力した時||`` と ``||agent:エージェントを移動||`` を使って、金の感圧板まで進ませよう。方向を **上** にすることもできるよ。できたら **実行（▶）** を押し、Minecraftに戻ってチャットコマンドを入力してね。



```ghost
player.onChat("up", function () {
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
})

```  

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
