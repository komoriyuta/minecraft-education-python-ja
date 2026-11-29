### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 鉱山

```template
let found_diamond = 0;
while (found_diamond < 3) {

}
```

```customts
namespace agent {
    /**
    * 指定した方向の鉱石の種類を返します。
    */
    //% block="本棚に魔法の本がある %direction"
    //% direction.defl=FORWARD
    export function checkOre(direction: SixDirection): Block {
        if (agent.inspect(AgentInspection.Block, direction) == RED_NETHER_BRICK) {
            return DIAMOND_ORE
        } else if (agent.inspect(AgentInspection.Block, direction) == NETHER_BRICK) {
            return DIRT
        } else {
            return agent.inspect(AgentInspection.Block, direction)
        }
    }

    /**
    * ダイヤモンド鉱石に印をつけます。
    */
    //% block="ダイヤモンド鉱石に印をつける"
    export function markDiamond(): void {
        if (checkOre(FORWARD) != AIR) {
            agent.setSlot(2)
            agent.place(UP)
        } else {
            player.say("ブロックが見つからなかったよ")
        }
        loops.pause(300)
    }

    /**
    * 取り除く鉱石に印をつけます。
    */
    //% block="取り除く印をつける"
    export function markBin(): void {
        if (checkOre(FORWARD) != AIR) {
            agent.setSlot(1)
            agent.place(UP)
        } else {
            player.say("ブロックが見つからなかったよ")
        }
        loops.pause(300)
    }
}
```

## 掘った鉱石を分けよう @showdialog
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-4/mine/cover.jpg)

鉱山へようこそ！ 今日掘った鉱石を分けるお手伝いをしよう。部屋にはほこりが多く、人が入れないので、エージェントで鉱石を調べて印をつけてね。
この課題では、ダイヤモンド鉱石を3つ見つけます。


## while のくりかえし @showdialog
3つのダイヤモンド鉱石が全部見つかるまで、`||loops:while||` でくりかえそう。

見つけた数を変数に入れ、`< 3` を条件にします。`<` は「左の値が右の値より小さい」という意味です。

`||loops:while||` の例を見てみよう。


```python
found_diamond = 0
while found_diamond < 3:
    player.say("くりかえしているよ！")
```

## 課題1

特別な関数 `||agent:agent.check_ore||` で、指定した方向の鉱石の種類を調べられるよ。

**くりかえしの中に `||logic:if||` を入れ、`||agent:agent.check_ore||` で前が `DIAMOND_ORE` か調べよう。そうなら `found_diamond` を1増やし、`||player:player.say||` で「ダイヤモンドを見つけた」と表示してね。**

```python
found_diamond = 0
while found_diamond < 3:
    if agent.check_ore(FORWARD) == DIAMOND_ORE:
        player.say("ダイヤモンドを見つけたよ")
        found_diamond = found_diamond + 1
```

## ダイヤモンドに印をつけよう @showdialog
ダイヤモンド鉱石を見つけたら、`||agent:agent.mark_diamond||` で印をつけよう。鉱山の人が加工する場所をわかるようにします。

ほかの鉱石には、取り除く印をつけます。if のあとに `||logic:else||` を加え、その中で `||agent:agent.mark_bin||` を使おう。else は if の条件に合わないときに実行されるよ。

## 課題2
**`||player:player.say||` を `||agent:agent.mark_diamond||` に変えて、鉱石の場所を知らせよう。**

```python
found_diamond = 0
while found_diamond < 3:
    if agent.check_ore(FORWARD) == DIAMOND_ORE:
        agent.mark_diamond()
        found_diamond = found_diamond + 1
```

## 課題3
**while の中に `||logic:else||` を加え、ダイヤモンド以外なら `||agent:agent.mark_bin||` を実行しよう。**


```ghost
found_diamond = 0
while found_diamond < 3:
    if agent.check_ore(FORWARD) == DIAMOND_ORE:
        agent.mark_diamond()
        found_diamond = found_diamond + 1
    else:
        agent.mark_bin()
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
