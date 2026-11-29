### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @flyoutOnly 1
### @explicitHints 1


# エージェントでごみを全部集めよう！

## ステップ1
``||agent:エージェントが破壊||`` と ``||agent:エージェントがすべて集める||`` を使って、カメの通り道をきれいにしよう。``||loops:くりかえし||`` を使うと、コードを短くまとめられるよ。できたら **実行（▶）** を押し、Minecraftで動かしてね。


```ghost
player.onChat("garbage", function () {
    for (let index = 0; index < 4; index++) {
        agent.turn(LEFT_TURN)
        agent.move(FORWARD, 1)
        agent.destroy(FORWARD)
        agent.collectAll()
    }
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
