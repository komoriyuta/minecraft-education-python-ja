### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration false 
### @explicitHints 1


# 高い場所へ登ろう！

## ステップ1
**オークの板材** で高さ **10ブロック** の塔を建てよう。まず ``||agent:エージェントにブロックやアイテムを渡す||`` で板材を **64個** 用意してね。``||agent:エージェントが置く||`` で **前・左・右** に板材を置こう。置いたら **上に移動** します。

#### ~ tutorialhint
``||loops:くりかえし||`` を使って、回数を **10** にしてみよう。

## ステップ2
塔から **下へ** 移動しながら、高さ **10ブロック** の **はしご** をかけよう。自分が登るために使うよ！

#### ~ tutorialhint
``||agent:エージェントにブロックを渡す||`` で、**はしごを64個** 用意するのを忘れないでね。


```ghost
player.onChat("tower", function () {
    agent.move(FORWARD, 1)
    agent.setItem(LADDER, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.place(FORWARD)
        agent.move(UP, 1)
    }
    agent.move(DOWN, 10)
})

``` 



```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
