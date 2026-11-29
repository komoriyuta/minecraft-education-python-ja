### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 葉っぱを取り除こう！

## ステップ1
**前に進みながら葉っぱを8ブロック** 取り除こう。これが **16列** あります。``||agent:前をこわす||`` と ``||agent:前へ移動||`` を **8回** くりかえしてね。
#### ~ tutorialhint
```blocks
player.onChat("foliage", function () {
    for (let index = 0; index < 8; index++) {
        for (let index = 0; index < 8; index++) {
        	
        }
    }
})

```

```ghost
player.onChat("foliage", function () {
    for (let index = 0; index < 8; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
        for (let index = 0; index < 2; index++) {
            agent.move(FORWARD, 1)
            agent.turn(RIGHT_TURN)
        }
    }
})
``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
