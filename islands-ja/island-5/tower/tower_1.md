### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 塔

```customts
/**
 * 望遠鏡のための命令です。
 */
//% color=purple weight=100 icon="\uf002" block="望遠鏡"
namespace telescope {
    /**
    * エージェントで塔を作り始めます。
    */
    //% block="塔を建て始める"
    export function start_building() {
        agent.teleport(world(1018,159,79), NORTH)
        build_tower()  // user function
        loops.pause(2000)
        let timer = 0
        while (timer < 30) {
            if (blocks.testForBlock(EMERALD_BLOCK, world(1027,154,60))){
                // 塔A
                agent.teleport(world(1009,159,70), NORTH)
                build_tower()
                // 塔B
                agent.teleport(world(1027,159,70), NORTH)
                build_tower()
                break
            }
            if (blocks.testForBlock(NETHER_WART_BLOCK, world(1027,154,60))) {
                player.say("塔に直すところがありそうだよ")
                throw "build_tower を見直してね。"
            } else {
                loops.pause(1000)
                timer ++
            }
        }
        if (timer === 30) {
            player.say("塔を作る関数を見直してみてね")
            player.say("建築の人に塔をリセットしてもらい、もう一度試そう")
            throw "build_tower を見直してね。"
        }
    }
}

namespace agent {
    /**
    * 持っているブロックで正方形を作ります。
    */
    //% block="幅 $size の正方形を作る"
    export function draw_square(size: number){
        [FORWARD, RIGHT, BACK, LEFT].forEach((dir) => {
            for(let pos = 0; pos < size-1; pos++){
                agent.place(DOWN)
                agent.move(dir, 1)
            }
        })
    }
}
```

```template

// この行より上にコードを書こう
telescope.start_building()
```

## 望遠鏡を支える塔を建てよう @showdialog
新しい望遠鏡を支える塔が必要だよ。建築の人たちを手伝い、土台を作ろう。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-5/tower/cover.jpg)

## はじめに

今回は **関数** を使います。関数は、何度も呼び出せる小さな処理のまとまりです。たとえば `||player:player.say()||` は、チャットに文字を出す関数だよ。

この課題では、建築の人たちが関数を呼び出して試してくれます。

## ステップ1

`build_tower()` という名前の関数を作ってほしいそうです。

次のように書こう。
`def build_tower():`

- `def`：新しい関数を作ることを表します。
- `build_tower():`：関数の名前です。実行したいときは `build_tower()` と書きます。

```python
def build_tower():
    # あとでここに処理を加えます
    pass
```

## ステップ2

高さ `15ブロック` の塔を建てるために、関数の中で ``||loops:for||`` を `15回` くりかえそう。

関数の中のコードは、行のはじめに空白4つを入れて **インデント** します。

**`range(15)` で、`0` から `14` まで15回くりかえす ``||loops:for||`` を加えよう。**

```python
def build_tower():
    for height in range(0, 15):
        # あとでここに処理を加えます
        pass
```

## ステップ3

*実行すると、エージェントは自動でダイヤモンドのブロックへ移動します。*

くりかえすたびに上へ1ブロック進み、塔を1段ずつ作ろう。

**for の中で、``||agent:move||`` を使って `UP` に `1ブロック` 進もう。**

```python
def build_tower():
    for height in range(0, 15):
        agent.move(UP, 1)
```

## ステップ4

上へ進むたびに ``||agent:agent.draw_square()||`` で1段作ろう。エージェントのいる場所に正方形を作れます。

``||agent:agent.draw_square()||`` に渡すのは、正方形の幅です。5なら5×5になります。

**幅を `3` にして `agent.draw_square()` を実行するコードを加えよう。**

## コードを動かそう
できたら実行しよう。建築の人たちがエージェントで塔を作ってくれるよ。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
