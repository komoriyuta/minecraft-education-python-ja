### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 船を港につけよう ― その2

## わたり板をかけよう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/ship/gangplank.jpg)

ハッチをおおえたね。船長ができるだけ港に近づけてくれたよ。

港へわたるための板をかけよう。エージェントのスロット1には板材が入っています。

## わたり板を作ろう

**``||loops:for||`` を使い、`FORWARD` に進みながら下にブロックを置いて、港まで板をかけよう。島までの距離を考えてみてね！**

```python
for i in range(8):
    agent.move(FORWARD, 1)
    agent.place(DOWN)
```

## わたり板ができた！

できたらこの画面を閉じて、町を探検しよう。


```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
