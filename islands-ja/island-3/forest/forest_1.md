### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 森

```template
# 前のブロックをこわします。続きは自分で書いてみよう！
agent.destroy(FORWARD)



# この上にコードを書こう
```

```ghost
agent.move(FORWARD, 1)
agent.destroy(FORWARD)
for (let i = 0; i < 5; i++){
    agent.destroy(UP)
    agent.move(UP, 1)
    player.say("上へ1ブロック")
}
```

## 木を切り取ろう @showdialog

くさった木を取り除くお手伝いをしよう！ 上下に飛べるエージェントで、木の幹を取り除いてね。

上の部分は足場と支えで固定してあるので、作業中にくずれる心配はないよ。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/forest/cover.png)

## ステップ1

まず、いちばん下の4ブロックを取り除こう。``||agent:agent.destroy||`` でこわし、``||agent:agent.move||`` で次へ動かしてね。

**``||agent:agent.destroy||`` と ``||agent:agent.move||`` で、いちばん下の原木4つを取り除こう！**

```spy
agent.destroy(FORWARD)
agent.move(FORWARD, 1)
agent.destroy(FORWARD)
agent.move(BACK, 1)
agent.move(RIGHT, 1)
agent.destroy(FORWARD)
agent.move(FORWARD, 1)
agent.destroy(FORWARD)
```

## ステップ2

次は縦に積まれた原木を取り除こう。``||loops:for||`` で同じコードを決めた回数だけくりかえせます。

**12回くりかえす ``||loops:for||`` を作ろう。**

*書き方を忘れたら、ヒントを見てね。*


```spy
for (let count = 0; count < 12; count++){
    // くりかえす処理
    player.say("やあ")
}
```

## ステップ3

for の中で、エージェントの上をこわしてから上へ進むようにしよう。

**``||agent:agent.destroy||`` と ``||agent:agent.move||`` で、原木を `12個` 取り除こう。**

```diffspy
for (let count = 0; count < 12; count++){
    // くりかえす処理
    player.say("やあ")
}
-------------------------
for (let count = 0; count < 12; count++){
    agent.destroy(FORWARD)
    agent.move(UP, 1)
}
```

## 残りの幹も取り除こう

できたね！

縦の1列を取り除けたら、残りの列のいちばん下へ動かして、全部取り除こう。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
