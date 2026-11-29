### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 塔を建てよう

```customts
agent.teleport(world(-517, 139, 712), WEST)
let agent_or = agent.getOrientation()
if (agent_or == EAST) {
    agent.turnLeft()
    agent.turnLeft()
}

if (agent_or == SOUTH) {
    agent.turnRight()
}

if (agent_or == EAST) {
    agent.turnLeft()
}
```

```template
function create_layer(): void{

}
```

## はじめに @showdialog

探検したあと、拠点へ戻れるように目印の塔を作ろう。2つの流れに分けてプログラムを書きます。

- 1つ目は、塔の1段を作る関数です。
- 2つ目は、その関数で塔を作り、てっぺんにグロウストーンを置く処理です。

### 1段作る関数

> **処理の流れ**
>
> 1. create_layer を呼ぶ
> 2. 4回くりかえす：下に石を置く → 前へ1歩 → 右を向く
> 3. 呼び出した場所へ戻る

### 全体の流れ

> **処理の流れ**
>
> 1. 石64個とグロウストーン1個を用意する
> 2. 3回くりかえす：上へ1歩 → create_layer を呼ぶ
> 3. 右へ1歩 → スロット2を選ぶ → 前にグロウストーンを置く

## 関数 ― パート1

> **処理の流れ**
>
> 1. create_layer を呼ぶ
> 2. 4回くりかえす：下に石を置く → 前へ1歩 → 右を向く
> 3. 呼び出した場所へ戻る

用意された関数に、このステップの処理を書こう。

```python
def create_layer():
    for i in range(4):
        pass
```

- `create_layer` の中に、**4回くりかえす** for を作る。

## 関数 ― パート2

> **処理の流れ**
>
> 1. create_layer を呼ぶ
> 2. 4回くりかえす：下に石を置く → 前へ1歩 → 右を向く
> 3. 呼び出した場所へ戻る

関数の中のくりかえしに、次の処理を加えよう。

```
```

- スロット1の石を下に置く。
- エージェントを前へ動かす。

## 関数 ― パート3

> **処理の流れ**
>
> 1. create_layer を呼ぶ
> 2. 4回くりかえす：下に石を置く → 前へ1歩 → 右を向く
> 3. 呼び出した場所へ戻る

関数の中のくりかえしに、次の処理を加えよう。

```
```

- スロット1の石を下に置く。
- エージェントを前へ動かす。
- エージェントを右へ向ける。

## 全体のコード ― パート1

> **処理の流れ**
>
> 1. 石64個とグロウストーン1個を用意する
> 2. 3回くりかえす：上へ1歩 → create_layer を呼ぶ
> 3. 右へ1歩 → スロット2を選ぶ → 前にグロウストーンを置く

作った関数の下に、次の処理を書こう。

```
```

- スロット1に石を64個渡す。
- スロット2にグロウストーンを1個渡す。

## 全体のコード ― パート2

> **処理の流れ**
>
> 1. 石64個とグロウストーン1個を用意する
> 2. 3回くりかえす：上へ1歩 → create_layer を呼ぶ
> 3. 右へ1歩 → スロット2を選ぶ → 前にグロウストーンを置く

次のくりかえしを作ろう。

```
```

- 塔の高さに合わせて、3回くりかえす。

## 全体のコード ― パート3

> **処理の流れ**
>
> 1. 石64個とグロウストーン1個を用意する
> 2. 3回くりかえす：上へ1歩 → create_layer を呼ぶ
> 3. 右へ1歩 → スロット2を選ぶ → 前にグロウストーンを置く

くりかえしの中を、次のように完成させよう。

```
```

- 上へ1ブロック動かす。
- さっき作った関数を呼ぶ。

## 全体のコード ― パート4

> **処理の流れ**
>
> 1. 石64個とグロウストーン1個を用意する
> 2. 3回くりかえす：上へ1歩 → create_layer を呼ぶ
> 3. 右へ1歩 → スロット2を選ぶ → 前にグロウストーンを置く

塔のてっぺんにグロウストーンを置こう。

```
```

- エージェントを右へ動かす。
- スロット2を選ぶ。
- 前にグロウストーンを置く。

```ghost
def create_layer():
    agent.set_slot(1)
    for sides in range(4):
        agent.place(DOWN)
        agent.move(FORWARD, 1)
        agent.place(DOWN)
        agent.move(FORWARD, 1)
        agent.turn_right()

agent.set_item(STONE, 64, 1)
agent.set_item(GLOWSTONE, 1, 2)

for i in range(3):
    agent.move(UP, 1)
    create_layer()

agent.move(RIGHT, 1)
agent.set_slot(2)
agent.place(FORWARD)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
