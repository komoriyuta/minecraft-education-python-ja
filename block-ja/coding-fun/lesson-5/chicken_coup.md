### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# ニワトリの小屋

## ステップ1
**鉄格子を9個** 並べたものを **2段** 作ろう。これを **4辺** に作ります。2段目を作るときは ``||agent:エージェントを上に移動||`` を使ってね。

#### ~ tutorialhint
最後は、3つの ``||loops:くりかえし||`` を順に入れ子にします。鉄格子は64個より多く必要なので、十分に用意してね！

```ghost
player.onChat("chicken", function () {
    for (let index = 0; index < 2; index++) {
        agent.setItem(IRON_BARS, 1, 1)
        for (let index = 0; index < 4; index++) {
            for (let index = 0; index < 9; index++) {
                agent.place(DOWN)
                agent.move(FORWARD, 1)
            }
            agent.turn(RIGHT_TURN)
        }
        agent.move(UP, 1)
    }
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
