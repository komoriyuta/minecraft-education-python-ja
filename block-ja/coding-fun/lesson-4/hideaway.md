### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 竹のかくれ家

## ステップ1
砂地のそれぞれの辺に **竹を3本** 植えよう。``||agent:エージェントの向きを変える||`` も入れると、次の辺に進めるよ。

#### ~ tutorialhint
**くりかえし** を2つ使い、一方をもう一方の中に入れよう。
 
```ghost
player.onChat("bamboo", function () {
    for (let index = 0; index < 3; index++) {
        agent.setItem(BAMBOO, 64, 1)
        agent.place(DOWN)
        agent.move(FORWARD, 1)
    }
    agent.turn(RIGHT_TURN)
})
```



```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
