### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @flyoutOnly 1
### @explicitHints 1


# エージェントを金の感圧板まで動かそう！

## ステップ1
``||player:チャットコマンドを入力した時||`` を選び、**run** を **1** に変えよう。その中に ``||agent:エージェントを前に移動||`` を入れてね。歩数を **3** にすると、金の感圧板まで進めます。できたら **実行（▶）** を押そう。Minecraftに戻り、**T** キーでチャットを開いて **1** を入力してね。

#### ~ tutorialhint
``||agent:エージェントを移動||`` の数字を変えると、進む歩数を変えられます。``||agent:エージェントの向きを変える||`` で左や右を向くこともできるよ。



```ghost
player.onChat("1", function () {
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
})

``` 

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
