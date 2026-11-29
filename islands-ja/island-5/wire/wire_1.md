### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 配線

```customts
namespace positions {
    /**
    * 線を置くために、位置を調整します。
    */
    //% block="位置 %pos を配線用に調整する"
    export function correctLocation(pos: Position) {
        const y = pos.getValue(Axis.Y)+1
        return world(pos.getValue(Axis.X), y, pos.getValue(Axis.Z))
    }
}

namespace agent {
    /**
     * エージェントで線を置きます。
     */
    //% block="エージェントが線を置く %direction"
    //% direction.defl=DOWN
    export function placeWire(direction: SixDirection) {
        agent.setSlot(1)
        if (direction !== DOWN) {
            return
        }
        const agentLoc = agent.getPosition()
        const y = agentLoc.getValue(Axis.Y)-1
        const blockTest = blocks.testForBlock(AIR, world(agentLoc.getValue(Axis.X), y, agentLoc.getValue(Axis.Z)))
        if (blockTest){
            agent.place(DOWN)
        }
    }
}
```

```ghost
function test() {
    return
}

player.onTravelled(WALK, function () {
    let loc = player.position()
    loc = positions.correctLocation(loc)
    agent.teleport(loc, NORTH)
    agent.placeWire(DOWN)
})

```

## 発電所から線をつなごう @showdialog

望遠鏡で星を調べる準備ができたよ。最後に必要なのは電気！ 発電所と、望遠鏡の島にある変圧器の建物を線でつなごう。

線はこわれやすいので、エージェントで置いていきます。

自分のあとをついてきて、橋にそって線を置くコードを書けるかな？

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-5/wire/cover.jpg)

## ステップ1

歩くたびに動く関数 `on_travelled_walk()` を作ろう。

**`on_travelled_walk()` という関数を作ってね。**

```python
def on_travelled_walk():
    # このあとのステップで、ここにコードを書こう
    pass
```

## ステップ2

歩いた場所を知るために、変数 `loc` に ``||player:player.position()||`` を入れよう。

```python
def on_travelled_walk():
    loc = player.position()
```

## ステップ3
線を置く正確な場所を、`loc` から計算します。

`||positions:positions.correct_location()||` に `loc` を渡し、調整した位置をもう一度 `loc` に入れよう。

**次の行で、`loc` に `||positions:positions.correct_location(loc)||` の結果を入れよう。**

```python
def on_travelled_walk():
    loc = player.position()
    loc = positions.correct_location(loc)
```

## ステップ4
次は、調整した場所へ ``||agent:agent.teleport()||`` で移動させよう。

**`loc` の場所へ、`NORTH`（北）を向いてエージェントを移動させよう。**

```python
def on_travelled_walk():
    loc = player.position()
    loc = positions.correct_location(loc)
    agent.teleport(loc, NORTH)
```

## ステップ5
線を置いて、電気の通り道をつなごう。

発電所の人が、線と特別な関数を用意してくれたよ。``||agent:agent.place_wire()||`` に `DOWN` を渡せば、下に置けます。

**``||agent:agent.place_wire||`` で `DOWN` に置く処理を加えよう。**

```python
def on_travelled_walk():
    loc = player.position()
    loc = positions.correct_location(loc)
    agent.teleport(loc, NORTH)
    agent.place_wire(DOWN)
```

## ステップ5
最後に、歩いたら関数を呼ぶ設定をしよう。``||player:player.on_travelled()||`` に、移動方法の `WALK` と関数の名前を渡します。

**関数の外側、コードの最後に ``||player:player.on_travelled(WALK, on_travelled_walk)||`` を加えよう。**

## 線を置き始めよう！

実行したら、橋の右側の道をゆっくり歩こう。エージェントがついてきて線を置きます。**発電所の外部接続口** から始めてね。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
