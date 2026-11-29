### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 花できれいにかざろう！

## ステップ1
かくれ家の **4辺** に、それぞれ **タンポポを14本** 植えよう。エージェントは1辺に14本ずつ植えられるよ。

#### ~ tutorialhint
``||agent:エージェントにブロックを渡す||`` で、個数を決めるのも忘れないでね。


```ghost
player.onChat("flower", function () {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 14; index++) {
            agent.setItem(YELLOW_FLOWER, 64, 1)
            agent.place(DOWN)
            agent.move(FORWARD, 1)
        }
        agent.turn(RIGHT_TURN)
    }
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
