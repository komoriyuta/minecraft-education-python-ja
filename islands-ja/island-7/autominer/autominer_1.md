### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 自動で採掘しよう

```customts
const CAVE_LAVA = 11

agent.teleport(world(-440, 145, 669), SOUTH)
```

## はじめに @showdialog

次の流れにそって、Pythonのプログラムを作ろう。

エージェントで、作業できる坑道を掘ろう。次の流れにそってコードを書いてね。
前へ、高さ2ブロックのトンネルを掘る。
下に溶岩があるか調べる。あれば、
下にブロックを置く。

> **処理の流れ**
>
> 1. 石を64個用意する
> 2. 19回くりかえす：前をこわす → 前へ1歩 → 上をこわす
> 3. 下が溶岩なら → 下に石を置く
> 4. 次のくりかえしへ → 終わったら停止

## パート1
> **処理の流れ**
>
> 1. 石を64個用意する
> 2. 19回くりかえす：前をこわす → 前へ1歩 → 上をこわす
> 3. 下が溶岩なら → 下に石を置く
> 4. 次のくりかえしへ → 終わったら停止

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

```python
```
エージェントに石を64個渡そう。

## パート2
> **処理の流れ**
>
> 1. 石を64個用意する
> 2. 19回くりかえす：前をこわす → 前へ1歩 → 上をこわす
> 3. 下が溶岩なら → 下に石を置く
> 4. 次のくりかえしへ → 終わったら停止

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

```
```
0から18まで、19回くりかえす for を作ろう。

## パート3
> **処理の流れ**
>
> 1. 石を64個用意する
> 2. 19回くりかえす：前をこわす → 前へ1歩 → 上をこわす
> 3. 下が溶岩なら → 下に石を置く
> 4. 次のくりかえしへ → 終わったら停止

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

```
```
くりかえしの中で、前のブロックをこわし、前に1ブロック進み、上のブロックをこわそう。


## パート4
> **処理の流れ**
>
> 1. 石を64個用意する
> 2. 19回くりかえす：前をこわす → 前へ1歩 → 上をこわす
> 3. 下が溶岩なら → 下に石を置く
> 4. 次のくりかえしへ → 終わったら停止

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

**掘っているときに出てくる溶岩は、`CAVE_LAVA` で調べてね。**

```
```
下が `CAVE_LAVA` なら、下に石を置こう。


```ghost
agent.set_item(STONE, 64, 1)
agent.set_slot(1)

for i in range(19):
    agent.destroy(FORWARD)
    agent.move(FORWARD, 1)
    agent.destroy(UP)

    block = agent.inspect_block(DOWN)

    if block == CAVE_LAVA:
        agent.place(DOWN)
```

```ghost
block = agent.inspect_block(DOWN)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
