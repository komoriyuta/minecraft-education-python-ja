### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# ベッドでジャンプ

## はじめに @showdialog
ベッドではねると楽しいね！ 次の流れでプログラムを作ろう。

- プレイヤーがベッドの上ではねたか調べる。そうなら、
- 浮遊の効果をつける。
- 再生の効果をつける。

次の流れを参考にしよう。

> **処理の流れ**
>
> 1. はねたら、関数を呼ぶ
> 2. 足もとがベッド？
> 3. はい → 浮遊の効果をつける → 再生の効果をつける
> 4. いいえ → 何もしない

## パート1

> **処理の流れ**
>
> 1. はねたら、関数を呼ぶ
> 2. 足もとがベッド？
> 3. はい → 浮遊の効果をつける → 再生の効果をつける
> 4. いいえ → 何もしない

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

```python
```
プレイヤーが `BOUNCE`（はねる）ときに呼ばれる関数を作ろう。

## パート2

> **処理の流れ**
>
> 1. はねたら、関数を呼ぶ
> 2. 足もとがベッド？
> 3. はい → 浮遊の効果をつける → 再生の効果をつける
> 4. いいえ → 何もしない

このステップの処理をコードにしよう。困ったらヒントを見てね。できたら **次へ** を押そう。

```python
blocks.test_for_block(BED, player.position())
mobs.apply_effect(LEVITATION, mobs.target(NEAREST_PLAYER), 2, 1)
```

```ghost
def on_jump():
    if blocks.test_for_block(BED, player.position()):
        mobs.apply_effect(LEVITATION, mobs.target(NEAREST_PLAYER), 2, 1)
        mobs.apply_effect(REGENERATION, mobs.target(NEAREST_PLAYER), 3, 2)

player.on_travelled(BOUNCE, on_jump)
```

ベッドの上ではねていたら、いちばん近いプレイヤーに `LEVITATION`（浮遊）をつけよう。

上のコードを参考にしてね。

## パート3

> **処理の流れ**
>
> 1. はねたら、関数を呼ぶ
> 2. 足もとがベッド？
> 3. はい → 浮遊の効果をつける → 再生の効果をつける
> 4. いいえ → 何もしない

このステップの処理をコードにしよう。困ったらヒントを見てね。

```python
```
`LEVITATION` のあとに、いちばん近いプレイヤーへ `REGENERATION`（再生）をつけよう。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
