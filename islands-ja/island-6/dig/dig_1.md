### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 発掘

```customts
namespace agent {
    /**
    * エージェントの下に化石があるか調べます。
    */
    //% block="下に化石がある"
    export function isFossilBelow(): boolean {
        let block = agent.inspect(AgentInspection.Block, DOWN)
        return block == DEAD_FIRE_CORAL_BLOCK
    }
}

/**
 * 研究者の命令です。
 */
//% color=purple weight=100 icon="\uf0c3" block="研究者"
namespace scientist {
    /**
    * リストに化石の場所がすべて入っているか、研究者が確認します。
    */
    //% block="化石の場所を確認する %final"
    export function check(final: any[]): void {

        let solution = [world(1019, 139, 110), world(1018, 139, 111), world(1017, 139, 109)].sort()
        let final_sorted = final.sort()

        let list_equal = true

        if (solution.length !== final_sorted.length) {
            list_equal = false
        };
        for (let i = 0; i < solution.length; i++) {
            if (!positions.equals(solution[i], final_sorted[i])) {
                list_equal = false
            };
        }

        if (list_equal) {
            blocks.place(DIAMOND_BLOCK, world(991, 144, 122))
        } else {
            player.say("\n化石がない場所も入っているみたい。\nもう一度確かめてね。")
        }
    }
}
```

## 恐竜の化石を探そう @showdialog
島の調査チームが、大昔の遺物を見つけたよ。エージェントで地面の下の化石を探そう！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-6/dig/cover.png)

## リスト @showdialog
エージェントのセンサーで化石の場所を探し、発掘チームに伝えます。

見つけた場所をリストに入れておき、調査が終わったらまとめて渡そう。

リストの作り方をおさらいしよう。

`||agent:agent.is_fossil_below()||`

```python

my_list = [] # This is an empty list, with no items

```

## 空のリストを作ろう
**化石の座標をあとから入れられるように、`coordinates` という空のリストを作ろう。**

```python
coordinates = []
```

## for を2つ組み合わせよう
for を入れ子にすると、縦と横に広がる場所を順に調べられます。

for var in range(start, stop):

**`||loops:for||` を2つ、入れ子にして作ろう。どちらも `range(3)` で3回ずつくりかえします。**

**外側は行を表す `row`、内側は列を表す `col` を使おう。**

**say で `row` と `col` を表示し、思ったとおりに動くか確かめよう。**
```python
coordinates = []

for row in range(0, 4):
    for col in range(0,4):
        player.say(row)
        player.say(col)
```

## エージェントを動かそう
全体を調べるには、エージェントを動かす必要があります。

**内側の for で `||agent:agent.move||` を使って前へ1ブロック進もう。内側の for が終わるたびに、後ろへ3、左へ1ブロック動かして次の行へ進もう。**

**2つの for が全部終わったあと、右へ3ブロック動かして、最初の場所に戻そう。**

```python
coordinates = []

for row in range(0, 4):
    for col in range(0,4):
        player.say(row)
        player.say(col)
        agent.move(FORWARD, 1)
    agent.move(BACK, 3)
    agent.move(LEFT, 1)
agent.move(RIGHT, 3)
```

## リストに追加しよう @showdialog
リストの最後に値を加えるには、`||arrays:append||` を使います。

たとえば、エージェントの座標を `coordinates` に加えるなら、次のように書きます。

```python
agent_pos = agent.get_position()
coordinates.append(agent_pos)
```

```ghost
if agent.is_fossil_below():
    scientist.check([])
```

## 化石を調べよう
化石の場所を調査チームに知らせよう。

**内側の for で、移動する前に `||agent:agent.is_fossil_below||` で下を調べよう。化石があれば、エージェントの座標をリストに追加してね。**

**コードの最後で `||scientist:scientist.check(coordinates)||` を実行し、リストを確認して課題を終えよう。**

```python
if agent.is_fossil_below():
    coordinates.append(agent.get_position())
```

```ghost
coordinates = []

for row in range(0, 4):
    for col in range(0,4):
        player.say(row)
        player.say(col)
        if agent.is_fossil_below():
            coordinates.append(agent.get_position())
        agent.move(FORWARD, 1)
    agent.move(BACK, 3)
    agent.move(LEFT, 1)
agent.move(RIGHT, 3)

scientist.check(coordinates)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
