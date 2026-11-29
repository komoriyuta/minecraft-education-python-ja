### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 農場

```customts
/**
* 小麦とニンジンを分ける命令です。
*/
namespace agent {
    /**
    * 下の種を小麦として認めます。
    */
    //% block="下の種を小麦として認める"
    export function approve(): void {
        agent.setSlot(1)
        agent.place(UP)
    }

    /**
    * 下の種をニンジンとして取り除きます。
    */
    //% block="下の種を取り除く"
    export function reject(): void {
        agent.setSlot(2)
        agent.place(UP)
    }
    
}
```

## ニンジンと小麦を見分けよう @showdialog
小麦畑からニンジンを取り除くお手伝いをしよう！
ピーターは、小麦とニンジンをまちがえて混ぜて植えてしまったんだ。エージェントはブロックの種類を調べられるので、見分けるコードを書いてみよう。
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/farm/PeterCover.png)

ピーターが、種に印をつける2つの特別な関数を用意してくれたよ。

- `agent.approve()`：下の種を小麦として認めます。

- `agent.reject()`：下の種をニンジンとして取り除きます。
## エージェントを動かそう

**白い目印がある最初の種まで、エージェントを前に3ブロック動かそう。**
   
**まだコードは実行しないでね！**

```python
agent.move(FORWARD, 3)
```

## エージェントでブロックを調べよう
種の上に着いたら、種類を調べよう。使う命令は `||agent:agent.inspect(AgentInspection.BLOCK, DIRECTION)||` だよ。

**下を調べて、結果を `block` という新しい変数に入れよう。**
**次に、`block` に入っている値を `say` で表示しよう。**

```python
agent.move(FORWARD, 3)
block = agent.inspect(AgentInspection.BLOCK, DOWN)
player.say(block)
```

## if のおさらい @showdialog

さっき調べた種は `WHEAT`（小麦）だったね。小麦を見つけたときに何をするか、`if` で決めよう。
書き方をおさらいしよう。

```python
if (condition):
    # 条件が正しいときの処理
```

**変数に値を入れるときは `=` を1つ、値が等しいか調べるときは `==` を使います。**

例を見てみよう。

```python
name = "bob"
if (name == "bob"):
    say("It's bob!")
```

## 調べた結果を if で使おう
if の次の行に、実行するコードを書きます。行のはじめを1段右にずらしてね。

`||logic:if (condition):||`
# ここに処理を書く

**`||logic:if||` で、ブロックが `WHEAT` と等しいか調べよう。等しければ `||agent:agent.approve()||` を実行してね。**

```python
block = agent.inspect(AgentInspection.BLOCK, DOWN)
player.say(block)
if block == WHEAT:
    agent.approve()
```


## else のおさらい @showdialog
ここまでできたね！ `else` を使って、小麦ではないものを取り除こう。
`else` の書き方をおさらいしよう。
```python
if (condition):
    # 条件が正しいときの処理
else:
    # 条件が正しくないときの処理
```

例を見てみよう。

```python
name = "bob"
if (name == "bob"):
    say("It's bob!")
else:
    say("It isn't bob!")
```

## else を加えよう
`||logic:if (condition):||`
# ここに処理を書く
`||logic:else:||`
# それ以外のときの処理を書く

else を加えて、その中で `||agent:reject||` を実行しよう。

```python
if block == WHEAT:
    agent.approve()
else:
    agent.reject()
```

## 残りもくりかえそう
`||logic:else||` ができたら、何度か実行して畑の端まで進もう。4か所を全部調べたら、ピーターに話しかけてね。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
