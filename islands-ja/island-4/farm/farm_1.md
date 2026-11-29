### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0


# 農場
```customts
namespace agent {
    /**
    * 指定した方向の花の種類を返します。
    */
    //% block="花の種類を調べる %direction"
    export function checkFlower(direction: SixDirection): Block {
        let block = agent.inspect(AgentInspection.Block, direction);
        if (block == POINTED_DRIPSTONE) {
            return POPPY;
        } else {
            return block;
        }
    }
}
```


## 花を自動で選んで集めよう @showdialog
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-4/farm/cover.jpg)

**庭師**：「*植物園へようこそ！ 赤い染料を作るためのポピーを、エージェントと集めてくれるかな？*」

`||loops:while||` を使い、**必要な数が集まるまで** ポピーを取り続けよう。4本集まったら止まります。

## 課題1
**`||loops:while||` の条件に `||agent:agent.get_item_count(1)||` を使い、スロット1のポピーが4本未満の間くりかえそう。**

```python-ignore
while agent.get_item_count(1) < 4:
```

## 課題2

**くりかえしの中に `||agent:agent.move||` を入れ、ポピーが4本未満の間 `FORWARD` に進むようにしよう。**

いつでも笛でエージェントを呼び戻せるよ。

```python
while agent.get_item_count(1) < 4:
    agent.move(FORWARD, 1)
```

## 花を調べて摘もう @showdialog
下にある花の種類を調べて、摘むかどうか決めよう。
`||agent:agent.check_flower||` に `DOWN` を渡すと、下にある花の種類がわかります。
その結果が `"POPPY"`（ポピー）か、`||logic:if||` で調べよう。
ポピーなら、`||agent:agent.destroy||` に `DOWN` を渡して摘めます。

## 課題3
**while の中に `||logic:if||` を入れ、`||agent:agent.check_flower||` の結果が `"POPPY"` か調べよう。**
**ポピーなら `||agent:agent.destroy||` を実行してね。調べるのもこわすのも `DOWN`（下）です。**

```python
while agent.get_item_count(1) < 4:
    agent.move(FORWARD, 1)
    if agent.check_flower(DOWN) == POPPY:
        agent.destroy(DOWN)
```

## 課題4
1列調べたら、次の列へ進もう。while の前に `||agent:agent.move||` と `||agent:agent.turn||` を加え、次の列から始められるようにしてね。
曲がる方向を変えながら何度かくりかえして、全部の列を調べよう。

```ghost
agent.turn(LEFT)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
