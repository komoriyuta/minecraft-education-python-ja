### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0


# ロケット
ロケットを打ち上げられるか点検しよう

```template
let accepted_blocks = [COAL_BLOCK, CONCRETE, GRAY_STAINED_GLASS, BLOCK_OF_QUARTZ, QUARTZ_STAIRS, IRON_BARS];

let block = agent.inspect(AgentInspection.Block, FORWARD);

if () {
    // 上の if を完成させよう
    player.say("使えるよ")
    agent.accept()
}
```

```customts
namespace agent {
    /**
    * 使えるブロックとして、研究者に知らせます。
    */
    //% block="使える印をつける"
    export function accept(): void {
        agent.setSlot(1);
        agent.place(BACK);
    }

    /**
    * 修理が必要なブロックとして、研究者に知らせます。
    */
    //% block="修理の印をつける"
    export function deny(): void {
        agent.setSlot(2);
        agent.place(BACK);
    }
}
```

## ロケットの修理 @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-6/rocket/cover.png)
ロケットにひびが入っていないか、エージェントで調べよう。傷んだブロックを見つけたら、修理の印をつけてね。

## リストにあるか調べよう @showdialog

前のブロックが、研究者にもらった `accepted_blocks` のリストにあるか確認しよう。このリストには、使ってよいブロックが入っています。

`in` を使うと、簡単に調べられます。

`in` は、値が **リストに入っているか** 調べます。入っていれば `True` になります。例を見てみよう。

```python
my_list = ["A", "B", "C", "D"]
if "B" in my_list:
    say("True!") # This would print "True!" as "B" is in my_list
```

## ステップ1
**`in` を使い、`block` が `accepted_blocks` に入っているか調べる if を完成させよう。**

`||logic:if item in list:||`

```python
if block in accepted_blocks:
    player.say("使えるよ")
    agent.accept()
```


## ステップ2
使えるブロックに印をつけられたね。次は、使えないブロックの処理を加えよう。

**else を加え、`||player:player.say("修理が必要")||` と `||agent:agent.deny()||` を実行しよう。**

```python
if block in accepted_blocks:
    player.say("使えるよ")
    agent.accept()
else:
    player.say("修理が必要")
    agent.deny()
```

## ステップ3
ロケットの高さは26ブロックです。for で、下から上まで順に点検しよう。

**ブロックを調べる処理と if / else を `||loops:for||` に入れよう。毎回、最後に `||agent:agent.move||` で `UP` に1ブロック進み、26回くりかえしてね。**

```python
for i in range(26):
    player.say("26回くりかえすよ")
```

```ghost
agent.move(UP, 1)
```

```ghost
agent.accept()
agent.deny()
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
