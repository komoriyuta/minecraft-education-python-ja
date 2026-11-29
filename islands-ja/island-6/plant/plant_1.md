### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 植物

```customts
/**
 * 研究者の命令です。
 */
//% color=purple weight=100 icon="\uf0c3" block="研究者"
namespace scientist {
    /**
    * 植物の水分の値を調べます。
    */
    //% block="植物 %plant の水分"
    export function getHydration(plant: any): string {
        if (plant == ORANGE_TULIP) {
            return "水分：8"
        }
        
        if (plant == OAK_SAPLING) {
            return "水分：3"
        }
        
        if (plant == 32) {
            return "水分：0"
        }
        
        return "不明：0"
    }

    /**
    * 植物の栄養の値を調べます。
    */
    //% block="植物 %plant の栄養"
    export function getNutrition(plant: any): string {
        if (plant == ORANGE_TULIP) {
            return "栄養：4"
        }
        
        if (plant == OAK_SAPLING) {
            return "栄養：5"
        }
        
        if (plant == 32) {
            return "栄養：7"
        }
        
        return "不明：0"
    }

    /**
    * 植物の丈夫さを調べます。
    */
    //% block="植物 %plant の丈夫さ"
    export function getStrength(plant: any): string {
        if (plant == ORANGE_TULIP) {
            return "丈夫さ：3"
        }
        
        if (plant == OAK_SAPLING) {
            return "丈夫さ：5"
        }
        
        if (plant == 32) {
            return "丈夫さ：6"
        }
        
        return "不明：0"
    }

    /**
    * 渡した情報を研究者が確認します。
    */
    //% block="植物の情報を確認する %answer"
    export function submit(answer: any[]) {
        let block = answer[0]
        if ([ORANGE_TULIP, OAK_SAPLING, 32].indexOf(block) < 0) {
            player.say("その植物は、今は調べていないみたいだよ")
            player.say("正しいブロックを見ているか確かめてね")
            return
        }
        
        let proof: any[] = [block, getHydration(block), getNutrition(block), getStrength(block)]

        if (answer[0] == proof[0] && answer[1] == proof[1] && answer[2] == proof[2] && answer[3] == proof[3]) {
            for (let e of answer) {
                player.say("合っているよ")
            }
            player.say("全部ぴったり合っているよ！")
            blocks.place(DIAMOND_BLOCK, world(1054, 154, 139))
        } else if (answer.sort() == proof.sort()) {
            player.say("順番が違うみたい。もう一度確かめてね")
        } else {
            player.say("情報が合わないみたい。もう一度確かめてね")
        }
    }
    
}
```

## 植物を選ぼう @showdialog

宇宙研究センターで、宇宙へ送る植物を選ぼう。エージェントの特別な装置で植物の性質を調べ、宇宙でも育ちそうか確かめます。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-6/plant/cover.png)

## 下のブロックを調べよう
**`||agent:agent.inspect||` で下を調べ、結果を変数 `block` に入れよう。**

**`||blocks:blocks.name_of_block(ID)||` と `||player:player.say||` で、ブロックの名前を表示しよう。**

```python
block = agent.inspect(AgentInspection.BLOCK, DOWN)
player.say(blocks.name_of_block(block))
```

## リスト @showdialog
Pythonでは、`my_list` というリストを次のように作れます。

```python
my_list = ["A", "B", "C", "D"]
```

角かっこ `[ ]` の中に項目を書き、カンマで区切ります。

リストには変数も入れられるよ。

## 研究者の関数 @showdialog
植物の情報を調べるために、研究者が関数を用意してくれたよ。

`||scientist:scientist.get_hydration(block)||`

`||scientist:scientist.get_nutrition(block)||`

`||scientist:scientist.get_strength(block)||`

どれもブロックを引数として受け取ります。`||agent:agent.inspect||` で調べた値を使えるよ。

## 水分・栄養・丈夫さを調べよう
**`hydration`（水分）、`nutrition`（栄養）、`strength`（丈夫さ）の変数を作り、それぞれの関数の結果を入れよう。**

```python
block = agent.inspect(AgentInspection.BLOCK, DOWN)
player.say(blocks.name_of_block(block))

hydration = scientist.get_hydration(block)
nutrition = scientist.get_nutrition(block)
strength = scientist.get_strength(block)
```

## 植物の情報をまとめよう
**`block`、`hydration`、`nutrition`、`strength` の順にリストに入れ、`||scientist:scientist.submit||` に渡して研究者の結果と比べよう。**

最初の植物を正しく調べられたら、同じコードで残り2つも調べよう。エージェントは自動で移動します。

```python
plant_info = [...]

scientist.submit(plant_info)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
