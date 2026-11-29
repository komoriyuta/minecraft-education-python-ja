### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# ゾンビを知らせるアラーム

## はじめに @showdialog

次の流れにそって、Pythonのプログラムを作ろう。

> **処理の流れ**
>
> 1. 生き物が現れたら、関数を呼ぶ
> 2. ゾンビ？
> 3. はい → 雷の音を鳴らす → 全員に知らせる
> 4. いいえ → 何もしない

ゾンビが現れたことを、みんなに知らせる仕組みを作ろう！

次の流れにそって、Pythonのプログラムを作ろう。

- ゾンビが現れたか調べる。そうなら、
- 雷の音を鳴らす。
- 全プレイヤーにメッセージを送る。

## パート1

> **処理の流れ**
>
> 1. 生き物が現れたら、関数を呼ぶ
> 2. ゾンビ？
> 3. はい → 雷の音を鳴らす → 全員に知らせる
> 4. いいえ → 何もしない

このステップの処理をコードにしよう。

```python
def on_entity_spawned(mob, spawner):
    pass
events.on_entity_spawned(on_entity_spawned)
```

- 生き物が現れたときに呼ばれる関数を作る。

## パート2

> **処理の流れ**
>
> 1. 生き物が現れたら、関数を呼ぶ
> 2. ゾンビ？
> 3. はい → 雷の音を鳴らす → 全員に知らせる
> 4. いいえ → 何もしない

このステップの処理をコードにしよう。

```
```

- ゾンビなら、雷の音を鳴らしてチャットに知らせる。
- ゾンビでなければ何もしない。

```ghost
def on_entity_spawned(mob, spawner):
    if mob == ZOMBIE:
        music.play_sound(Sound.THUNDER)
        player.say("ゾンビが現れたよ！")
events.on_entity_spawned(on_entity_spawned)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
events
music=github:microsoft/makecode-minecraft-music#v0.0.8
```
