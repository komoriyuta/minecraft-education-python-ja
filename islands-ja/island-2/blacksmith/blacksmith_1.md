### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# かじ屋

```customts
/**
 * かじ屋の作業を手伝う命令です。
 */
//% color=Grey weight=100 icon="\uf0e3" block="かじ屋"
namespace blacksmith {
    /**
    * 指定した方向にある鉄鉱石の純度を調べます。
    */
    //% block="鉱石の純度を調べる %direction"
    //% direction.defl=FORWARD
    export function purity(direction: SixDirection): number {
        const block = agent.inspect(AgentInspection.Block, direction)
        switch(block){
            case IRON_ORE:
                return 4
            case 896:
                // 鉄の原石ブロック
                return 3
            case 153:  // Nether quartz ore
                return 2
            case 765: // Block of netherite
                return 1
            default:
                return 0
        }
    }

    /**
    * この鉱石に、使えないという印をつけます。
    */
    //% block="鉱石を使えないと判定する"
    export function deny():void {
        agent.setSlot(2)
        agent.place(UP)
    }

    /**
    * この鉱石に、使えるという印をつけます。
    */
    //% block="鉱石を使えると判定する"
    export function accept():void {
        agent.setSlot(1)
        agent.place(UP)
    }
}
```

```ghost
if(blacksmith.purity(FORWARD) <== 3) {
    player.say("純度は3以下です！")
    blacksmith.deny()
} else {
    blacksmith.accept()
}
```

## 質のよい鉄を選ぼう @showdialog
必要な鉄鉱石が集まったね。最後は、使えるくらい純度が高いか調べよう。かじ屋さんのために、エージェントで質のよい鉄を選ぶよ。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/blacksmith/cover.png)

## 鉄鉱石の純度を調べよう

かじ屋さんが、鉄の純度を調べる特別な関数 ``||blacksmith:blacksmith.purity()||`` を用意してくれたよ。

エージェントが調べる方向を、`FORWARD`（前）などで指定します。

*ここではコードを書かなくて大丈夫。次のステップへ進もう。*

## ステップ1

純度の高い鉄だけを選ぶために、``||logic:if||`` で、純度が3以下か調べよう。

Pythonでは `==` で「等しいか」調べるだけでなく、「より大きい」「より小さい」も調べられます。

**``||logic:if||`` を作り、鉱石の純度が `3以下`（`<=`）か調べよう。**

```python
if(blacksmith.purity(FORWARD) <= 3):
    player.say("純度は3以下です！")
    // 次のステップで、ここにコードを書こう
```

## ステップ2
純度が足りない鉄を見つけたら、``||blacksmith:blacksmith.deny()||`` で、使えないという印をつけよう。

**純度が3以下のときに ``||blacksmith:blacksmith.deny||`` を実行するようにしよう。**

```diffpython
if(blacksmith.purity(FORWARD) <= 3):
    player.say("純度は3以下です！")
------------------------------------
if(blacksmith.purity(FORWARD) <= 3):
    player.say("純度は3以下です！")
    blacksmith.deny()
```

## ステップ3

3以下のときの処理ができたね。次は、使える鉄鉱石のためのコードを加えよう。

使える鉱石には、``||blacksmith:blacksmith.accept()||`` で印をつけるよ。

**if のあとに `else` を加え、その中で ``||blacksmith:blacksmith.accept||`` を実行しよう。**

## 鉱石を全部調べよう！
コードができたら、鉄を全部調べ終えるまで、何度も動かしてみよう！

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
