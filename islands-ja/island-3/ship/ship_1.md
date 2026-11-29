### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 船を港につけよう

```template
for (let count = 0; count < 5; count++){
    player.say("こんにちは")
}
```

## くりかえしを使ってみよう @showdialog

同じコードを何度も書くかわりに、Pythonでは「ループ」というくりかえしの仕組みを使えます。

主なくりかえしは2種類あるよ。

- **for**：回数を決めてくりかえしたいときに使えます。

- **while**：回数がわからなくても、条件が成り立つ間くりかえせます。

この島では **for** を練習しよう。

``||loops:for||`` は、次のように書きます。

```spy
for (let count = 0; count < 5; count++){
    player.say("こんにちは")
}
```

このコードは `player.say("hello")` を5回実行します。

## 船のハッチをおおおう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/ship/captain.jpg)

**パパート船長**：「*もうすぐ港に着くよ。その前に、甲板のハッチをおおうのを手伝ってくれるかな？*」

## エージェントで甲板をおおおう

船長がエージェントのスロット1に **カーペット** を入れてくれたよ。``||loops:for||`` と ``||agent:agent.place()||`` で、ハッチの上に敷けるかな？

*1列終わったら、**笛** か ``||agent:agent.move()||`` で次の列へ動かし、もう一度実行してね。*

```spy
for (let count = 0; count < 6; count++){
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
