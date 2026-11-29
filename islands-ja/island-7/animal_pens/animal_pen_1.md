### @preferredEditor python
### @flyoutOnly true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0
### @explicitHints true

# 動物の囲い

## はじめに @showdialog

次の流れにそって、Pythonのプログラムを作ろう。

> **処理の流れ**
>
> 1. 始める
> 2. 自分のいる場所に牛を出す
> 3. ブタを出す
> 4. ヒツジを出す
> 5. 終わり

## 動物を出そう ― 1
   
> **処理の流れ**
>
> 1. 始める
> 2. 自分のいる場所に牛を出す
> 3. ブタを出す
> 4. ヒツジを出す
> 5. 終わり
まず、自分のいる場所に牛を出すコードを書こう。困ったらヒントを見てね。
できたら次へ進もう。

### ~ tutorialhint
次の例では、プレイヤーのいる場所に牛を出します。
```python
mobs.spawn(COW, player.position())
```


## 動物を出そう ― 2

> **処理の流れ**
>
> 1. 始める
> 2. 自分のいる場所に牛を出す
> 3. ブタを出す
> 4. ヒツジを出す
> 5. 終わり
次の部分もコードにしよう。困ったらヒントを見てね。
   
### ~ tutorialhint
次の例では、プレイヤーのいる場所に牛を出します。
ブタとヒツジも出してみよう。
```python
mobs.spawn(COW, player.position())
```


## もっと試そう @showdialog

動物を出すプログラムを、こんなふうに広げてみよう。

- 囲いの中に、ランダムに選んだ動物を出す（pos の代わりにワールド座標を使おう）。
- `||loops:for||` で、それぞれの場所に何匹も出す。
- フェンスで囲いを作って、動物が出ていかないようにする。

```ghost
import random

blocks.place(OAK_FENCE, player.position())

pos = positions.add(pos(0, 0, 0), pos(0, 0, 0))

pos_2 = world(0, 0, 0)
pos_3 = pos(0, 0, 0)


for i in range(3):
    rand_num = random.randint(1, 10)
    for i in range(rand_num):
        mobs.spawn(COW, player.position())
        
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
