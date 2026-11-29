### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0


# 滑走路
```customts
namespace agent {
    /**
    * エージェントを滑走路の左端へ戻します。
    */
    //% block="エージェントを左端へ戻す"
    export function returnAgent(): void {
        let position = agent.getPosition();

        let y = position.getValue(Axis.Y);
        let z = position.getValue(Axis.Z);

        let orientation = agent.getOrientation();

        agent.teleport(world(948, y, z), SOUTH);
    }
}

/**
 * 滑走路のための命令です。
 */
//% color=purple weight=100 icon="\uf018" block="滑走路"
namespace runway {
    /**
    * 滑走路の設計図を、リストで返します。
    */
    //% block="滑走路の設計図"
    export function getRunwayDesign(): boolean[][] {
        return [[false, false, false, false, false, false, false, false, false, false, false],
        [false, false, false, true, false, false, false, true, false, false, false],
        [false, false, false, true, false, false, false, true, false, false, false],
        [false, false, false, true, false, false, false, true, false, false, false],
        [false, false, false, false, false, false, false, false, false, false, false],
        [false, false, true, true, true, false, true, true, true, false, false],
        [false, false, false, true, false, false, true, false, true, false, false],
        [false, false, false, true, false, false, true, true, true, false, false],
        [false, false, false, true, false, false, true, false, true, false, false],
        [false, false, true, true, false, false, true, true, true, false, false]];
    }
}
```

```template
const runway_design = runway.get_runway_design();
for (const row of ) {
    player.say()
}
```

## 滑走路の印を作ろう @showdialog
飛行機をむかえる準備をしよう。

滑走路はもうすぐ完成です。飛行機が着陸する向きがわかるように、最後の印をつけよう。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-6/runway/cover.png)
## リストを使おう @showdialog

空港の責任者マリンダが、印をつける場所をリストで教えてくれたよ。まず例を見てみよう。

大きなリスト `large_list` の中の小さなリスト `small_list` を、for で順に取り出せます。今回は range を使いません。
```python
large_list = [ [1,2,3], [4,5,6], [7,8,9] ]
for small_list in large_list:
    player.output(smaller_list)
```

## 課題1
**`||loops:for||` を完成させて、滑走路の設計図の各行 `row` を取り出し、say で表示しよう。**

```python
runway_design = runway.get_runway_design()
for row in runway_design:
    player.say(row)
```

## 課題2
行を取り出せたら、その中のブロックを1つずつ取り出そう。

今度は、設計図の各 `row` から、それぞれの `block` を取り出します。

**今の for の中にもう1つ `||loops:for||` を作り、`row` の中の `block` を順に取り出そう。**

```python
runway_design = runway.get_runway_design()
for row in runway_design:
    for block in row:
        player.say(block)
```

## 課題3

ブロックを1つずつ調べられるようになったね。エージェントで移動しながら置こう。

`block` が `True` なら置き、それ以外なら置きません。

**内側の for に `||logic:if||` を入れ、`block` が True なら `||agent:agent.set_slot||` と `||agent:agent.place||` でスロット1のブロックを下に置こう。**

```python
runway_design = runway.get_runway_design()
for row in runway_design:
    for block in row:
        if block:
            agent.set_slot(1)
            agent.place(DOWN)
```

## 課題4 @showdialog

リストのとおりに置けるようになったね。次は、滑走路を移動する処理を加えよう。

くりかえしが2つあるので、`||agent:agent.move||` も2つ必要です。

- 1つ目：ブロックごとの処理が終わったら、次の場所へ動きます。

- 2つ目：1行終わったら、前へ動いて次の行へ進みます。

`||agent:agent.return_agent||` を使うと、1行終わるたびに左端へ戻せるよ。

## 課題4

**内側の for で `RIGHT` に動き、その for が終わったら `FORWARD` に動く、2つの `||agent:agent.move||` を加えよう。2つ目のあとに `||agent:agent.return_agent||` も入れてね。**

```ghost
for i in range(4):
    pass
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
