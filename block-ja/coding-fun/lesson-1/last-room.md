### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @flyoutOnly 1
### @explicitHints 1


# エージェントを上の金の感圧板まで動かそう！

## ステップ1
エージェントを金の感圧板まで動かそう。自分は一方の感圧板に乗り、エージェントはもう一方に乗せてね。できたら **実行（▶）** を押し、Minecraftに戻ってコードを動かそう。


```ghost
player.onChat("last", function () {
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
})
```  

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
